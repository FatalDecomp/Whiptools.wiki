using System;
using System.Collections.Generic;
using System.Runtime.CompilerServices;

public static class Mangler
{
    // Optional: easily disable rare/buggy families while debugging
    private const bool ENABLE_RLE_BYTE     = true;  // 0x60..0x6F (clone last byte)
    private const bool ENABLE_RLE_WORD     = true;  // 0x70..0x7F (clone last word)
    private const bool ENABLE_PREDICT_BYTE = true;  // 0x40..0x4F (byte predictor)
    private const bool ENABLE_PREDICT_WORD = true;  // 0x50..0x5F (word predictor)

    [MethodImpl(MethodImplOptions.AggressiveInlining)]
    private static int Remaining(int pos, int length) => length - pos;

    public static byte[] Mangle(byte[] input)
    {
        if (input == null) throw new ArgumentNullException(nameof(input));

        var output = new List<byte>(input.Length / 2 + 16);

        // SAFETY: always write uncompressed length in little-endian explicitly
        int n = input.Length;
        output.Add((byte)(n & 0xFF));
        output.Add((byte)((n >> 8) & 0xFF));
        output.Add((byte)((n >> 16) & 0xFF));
        output.Add((byte)((n >> 24) & 0xFF));

        var literals = new List<byte>(64);
        int pos = 0;

        while (pos < input.Length)
        {
            // Try specialized encodings first (optionally toggle while debugging)
            if (ENABLE_RLE_BYTE     && TryCloneLastByte(input, pos, literals, output, ref pos)) continue;
            if (ENABLE_RLE_WORD     && TryCloneLastWord(input, pos, literals, output, ref pos)) continue;
            if (ENABLE_PREDICT_BYTE && TryPredictByteSeq(input, pos, literals, output, ref pos)) continue;
            if (ENABLE_PREDICT_WORD && TryPredictWordSeq(input, pos, literals, output, ref pos)) continue;

            // Try back-reference
            if (TryBackref(input, pos, literals, output, ref pos)) continue;

            // Otherwise literal
            literals.Add(input[pos]);
            pos++;
            if (literals.Count == 63)
                FlushLiterals(literals, output);
        }

        FlushLiterals(literals, output);

#if DEBUG
        // Throws if a command would overrun the decompressed length or violate lookback
        VerifyStream(output.ToArray());
#endif

        return output.ToArray();
    }

    // ----------------- Literals (0x00..0x3F) -----------------

    private static void FlushLiterals(List<byte> literals, List<byte> output)
    {
        int idx = 0;
        while (idx < literals.Count)
        {
            int chunk = Math.Min(63, literals.Count - idx);
            // Do not emit zero-length literal packets
            if (chunk <= 0) break;

            output.Add((byte)chunk);
            for (int i = 0; i < chunk; i++)
                output.Add(literals[idx + i]);

            idx += chunk;
        }
        literals.Clear();
    }

    // ----------------- RLE byte (0x60..0x6F) -----------------

    private static bool TryCloneLastByte(byte[] input, int pos, List<byte> literals, List<byte> output, ref int newPos)
    {
        if (pos == 0) return false;
        byte val = input[pos];
        if (val != input[pos - 1]) return false;

        int run = 1;
        while (pos + run < input.Length && input[pos + run] == val) run++;
        if (run < 3) return false;

        FlushLiterals(literals, output);
        int remaining = Remaining(pos, input.Length);
        int toEmit = Math.Min(run, 18);
        toEmit = Math.Min(toEmit, remaining); // SAFETY: don’t overshoot end

        if (toEmit < 3) return false;

        byte ctrl = (byte)(0x60 | (toEmit - 3));
        output.Add(ctrl);

        newPos = pos + toEmit;
        return true;
    }

    // ----------------- RLE word (0x70..0x7F) -----------------

    private static bool TryCloneLastWord(byte[] input, int pos, List<byte> literals, List<byte> output, ref int newPos)
    {
        if (pos < 2 || pos + 1 >= input.Length) return false;

        byte a0 = input[pos], a1 = input[pos + 1];
        byte b0 = input[pos - 2], b1 = input[pos - 1];
        if (a0 != b0 || a1 != b1) return false;

        int runWords = 1;
        while (pos + 2 * runWords + 1 < input.Length)
        {
            if (input[pos + 2 * runWords] != b0 || input[pos + 2 * runWords + 1] != b1) break;
            runWords++;
        }
        if (runWords < 2) return false;

        FlushLiterals(literals, output);
        int remainingBytes = Remaining(pos, input.Length);
        int remainingWords = remainingBytes / 2; // SAFETY: decoder writes whole words
        int toEmit = Math.Min(runWords, 17);
        toEmit = Math.Min(toEmit, remainingWords); // SAFETY

        if (toEmit < 2) return false;

        byte ctrl = (byte)(0x70 | (toEmit - 2));
        output.Add(ctrl);

        newPos = pos + 2 * toEmit;
        return true;
    }

    // ----------------- Predictor bytes (0x40..0x4F) -----------------

    private static bool TryPredictByteSeq(byte[] input, int pos, List<byte> literals, List<byte> output, ref int newPos)
    {
        if (pos < 2) return false;

        int delta = input[pos - 1] - input[pos - 2];
        int len = 0;
        byte prev = input[pos - 1];
        while (pos + len < input.Length && input[pos + len] == (byte)(prev + delta))
        {
            prev = input[pos + len];
            len++;
        }
        if (len < 3) return false;

        FlushLiterals(literals, output);
        int remaining = Remaining(pos, input.Length);
        int toEmit = Math.Min(len, 18);
        toEmit = Math.Min(toEmit, remaining); // SAFETY

        if (toEmit < 3) return false;

        byte ctrl = (byte)(0x40 | (toEmit - 3));
        output.Add(ctrl);

        newPos = pos + toEmit;
        return true;
    }

    // ----------------- Predictor words (0x50..0x5F) -----------------

    private static bool TryPredictWordSeq(byte[] input, int pos, List<byte> literals, List<byte> output, ref int newPos)
    {
        if (pos < 4 || pos + 1 >= input.Length) return false;

        short w0 = BitConverter.ToInt16(input, pos - 4);
        short w1 = BitConverter.ToInt16(input, pos - 2);
        short delta = (short)(w1 - w0);

        int len = 0;
        short prev = w1;
        while (pos + 2 * len + 1 < input.Length)
        {
            short expect = (short)(prev + delta);
            short actual = BitConverter.ToInt16(input, pos + 2 * len);
            if (expect != actual) break;
            prev = actual;
            len++;
        }
        if (len < 2) return false;

        FlushLiterals(literals, output);
        int remainingBytes = Remaining(pos, input.Length);
        int remainingWords = remainingBytes / 2; // SAFETY
        int toEmit = Math.Min(len, 17);
        toEmit = Math.Min(toEmit, remainingWords); // SAFETY

        if (toEmit < 2) return false;

        byte ctrl = (byte)(0x50 | (toEmit - 2));
        output.Add(ctrl);

        newPos = pos + 2 * toEmit;
        return true;
    }

    // ----------------- Backrefs (0x80..0xBF / 0xC0..0xDF / 0xE0..0xFF) -----------------

    private static bool TryBackref(byte[] input, int pos, List<byte> literals, List<byte> output, ref int newPos)
    {
        int bestLen = 0;
        int bestDist = 0;
        int maxSearch = Math.Min(pos, 8194);
        int remaining = Remaining(pos, input.Length);

        // Find best match; never propose longer than remaining
        for (int dist = 3; dist <= maxSearch; dist++)
        {
            int s = pos - dist;
            int m = 0;
            int maxM = Math.Min(remaining, 260); // 260 is the long-copy max
            while (m < maxM && input[s + m] == input[pos + m]) m++;
            if (m > bestLen)
            {
                bestLen = m;
                bestDist = dist;
                if (bestLen == maxM) break;
            }
        }

        if (bestLen < 3) return false;

        FlushLiterals(literals, output);

        // Prefer long, then short, then fixed-3, clamping each time
        if (bestLen >= 5 && bestDist <= 8194)
        {
            int len = Math.Min(bestLen, 260);
            len = Math.Min(len, remaining); // SAFETY
            if (len >= 5)
            {
                EmitCopyLong(output, bestDist, len);
                newPos = pos + len;
                return true;
            }
        }
        if (bestLen >= 4 && bestDist <= 1026)
        {
            int len = Math.Min(bestLen, 11);
            len = Math.Min(len, remaining); // SAFETY
            if (len >= 4)
            {
                EmitCopyShort(output, bestDist, len);
                newPos = pos + len;
                return true;
            }
        }
        if (bestLen >= 3 && bestDist <= 66 && remaining >= 3)
        {
            EmitCopy3(output, bestDist); // always copies exactly 3 bytes
            newPos = pos + 3;
            return true;
        }

        return false;
    }

    private static void EmitCopy3(List<byte> output, int distance)
    {
        if (distance < 3 || distance > 66) throw new ArgumentOutOfRangeException(nameof(distance));
        int off = distance - 3;
        byte ctrl = (byte)(0x80 | off);
        output.Add(ctrl);
    }

    private static void EmitCopyShort(List<byte> output, int distance, int length)
    {
        if (distance < 3 || distance > 1026) throw new ArgumentOutOfRangeException(nameof(distance));
        if (length < 4 || length > 11) throw new ArgumentOutOfRangeException(nameof(length));

        int off = distance - 3;
        int offHi = (off >> 8) & 0x03;
        int offLo = off & 0xFF;
        byte ctrl = (byte)(0xC0 | ((length - 4) << 2) | offHi);
        output.Add(ctrl);
        output.Add((byte)offLo);
    }

    private static void EmitCopyLong(List<byte> output, int distance, int length)
    {
        if (distance < 3 || distance > 8194) throw new ArgumentOutOfRangeException(nameof(distance));
        if (length < 5 || length > 260) throw new ArgumentOutOfRangeException(nameof(length));

        int off = distance - 3;
        int offHi = (off >> 8) & 0x1F;
        int offLo = off & 0xFF;
        byte ctrl = (byte)(0xE0 | offHi);
        byte lenByte = (byte)(length - 5);
        output.Add(ctrl);
        output.Add((byte)offLo);
        output.Add(lenByte);
    }

#if DEBUG
    // ----------------- Stream verifier (debug only) -----------------

    private static void VerifyStream(byte[] encoded)
    {
        if (encoded == null || encoded.Length < 4) throw new Exception("Encoded stream too short");

        int outLen = encoded[0] | (encoded[1] << 8) | (encoded[2] << 16) | (encoded[3] << 24);
        int inPos = 4, outPos = 0;

        while (inPos < encoded.Length)
        {
            if (outPos > outLen) throw new Exception("Overwrote past end");
            int ctrl = encoded[inPos++];

            if (ctrl <= 0x3F)
            {
                int n = ctrl;
                if (outPos + n > outLen) throw new Exception("Literal overshoot");
                if (inPos + n > encoded.Length) throw new Exception("Input underrun on literals");
                outPos += n; inPos += n;
            }
            else if (ctrl <= 0x4F)
            {
                int need = (ctrl & 0x0F) + 3;
                if (outPos < 2) throw new Exception("Predict bytes needs 2 prior bytes");
                if (outPos + need > outLen) throw new Exception("Predict bytes overshoot");
                outPos += need;
            }
            else if (ctrl <= 0x5F)
            {
                int need = (ctrl & 0x0F) + 2;
                if (outPos < 4) throw new Exception("Predict words needs 4 prior bytes");
                if (outPos + 2 * need > outLen) throw new Exception("Predict words overshoot");
                outPos += 2 * need;
            }
            else if (ctrl <= 0x6F)
            {
                int need = (ctrl & 0x0F) + 3;
                if (outPos < 1) throw new Exception("RLE byte needs 1 prior byte");
                if (outPos + need > outLen) throw new Exception("RLE byte overshoot");
                outPos += need;
            }
            else if (ctrl <= 0x7F)
            {
                int need = (ctrl & 0x0F) + 2;
                if (outPos < 2) throw new Exception("RLE word needs 2 prior bytes");
                if (outPos + 2 * need > outLen) throw new Exception("RLE word overshoot");
                outPos += 2 * need;
            }
            else if (ctrl <= 0xBF)
            {
                int dist = (ctrl & 0x3F) + 3;
                if (dist < 3 || dist > 66) throw new Exception("Copy3 distance out of range");
                if (outPos < dist) throw new Exception("Copy3 backref before start");
                if (outPos + 3 > outLen) throw new Exception("Copy3 overshoot");
                outPos += 3;
            }
            else if (ctrl <= 0xDF)
            {
                if (inPos >= encoded.Length) throw new Exception("Missing short offLo");
                int offHi = ctrl & 0x03;
                int len = ((ctrl >> 2) & 0x07) + 4;
                int offLo = encoded[inPos++];
                int dist = (offHi << 8) + offLo + 3;
                if (dist < 3 || dist > 1026) throw new Exception("Short copy distance out of range");
                if (outPos < dist) throw new Exception("Short copy before start");
                if (outPos + len > outLen) throw new Exception("Short copy overshoot");
                outPos += len;
            }
            else
            {
                if (inPos + 1 >= encoded.Length) throw new Exception("Missing long off/len");
                int offHi = ctrl & 0x1F;
                int offLo = encoded[inPos++];
                int len = encoded[inPos++] + 5;
                int dist = (offHi << 8) + offLo + 3;
                if (dist < 3 || dist > 8194) throw new Exception("Long copy distance out of range");
                if (len < 5 || len > 260) throw new Exception("Long copy length out of range");
                if (outPos < dist) throw new Exception("Long copy before start");
                if (outPos + len > outLen) throw new Exception("Long copy overshoot");
                outPos += len;
            }

            if (outPos == outLen) break; // hard stop once full
        }

        if (outPos != outLen)
            throw new Exception($"Did not produce exact output length (got {outPos}, expected {outLen})");
    }
#endif
}