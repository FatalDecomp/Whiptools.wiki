Stats and formulas derived from [ROLLER](https://github.com/FatalDecomp/ROLLER).

Game engine runs at 36 Hz (before any speed up cheats).

# Speed units

`ENGINES.C` defines max speed constants for each gear for each car. `CAR.C` converts these into units used by the handling engine (`CONTROL.C`) and track files by multiplying them by 2.2 (let's call these "**Whips**").

`FUNC2.C` converts Whips into mph and km/h which are displayed in the UI.

* mph $= Whips / 3$

* km/h $= Whips \\times 0.625$

Note: 1 mph = 1.875 km/h in the Whiplashverse.

# Max speed in each gear

Normal car set:
<table>
    <tr>
      <th rowspan="2">Car</th>
      <th colspan="6">Max speed constant for each gear</th>
      <th colspan="3">V<sub>max</sub></th>
    </tr>
    <tr>
      <th>1</th>
      <th>2</th>
      <th>3</th>
      <th>4</th>
      <th>5</th>
      <th>6</th>
      <th><b>Whips</b></th>
      <th><b>mph</b></th>
      <th><b>km/h</b></th>
    </tr>
    <tr>
      <td><b>Auto Ariel</b></td>
      <td>48</td><td>69</td><td>106</td><td>153</td><td>199</td><td><b>260</b></td>
      <td><b>572.0</b></td><td><b>190.7</b></td><td><b>357.5</b></td>
    </tr>
    <tr>
      <td><b>DeSilva</b></td>
      <td>51</td><td>91</td><td>130</td><td>170</td><td>209</td><td><b>254</b></td>
      <td><b>558.8</b></td><td><b>186.3</b></td><td><b>349.3</b></td>
    </tr>
    <tr>
      <td><b>Pulse</b></td>
      <td>53</td><td>79</td><td>113</td><td>153</td><td>200</td><td><b>264</b></td>
      <td><b>580.8</b></td><td><b>193.6</b></td><td><b>363.0</b></td>
    </tr>
    <tr>
      <td><b>Global</b></td>
      <td>76</td><td>104</td><td>145</td><td>202</td><td><b>268</b></td><td></td>
      <td><b>589.6</b></td><td><b>196.5</b></td><td><b>368.5</b></td>
    </tr>
    <tr>
      <td><b>Million Plus</b></td>
      <td>38</td><td>64</td><td>95</td><td>139</td><td>183</td><td><b>256</b></td>
      <td><b>563.2</b></td><td><b>187.7</b></td><td><b>352.0</b></td>
    </tr>
    <tr>
      <td><b>Mission</b></td>
      <td>59</td><td>81</td><td>113</td><td>151</td><td>199</td><td><b>258</b></td>
      <td><b>567.6</b></td><td><b>189.2</b></td><td><b>354.8</b></td>
    </tr>
    <tr>
      <td><b>Zizin</b></td>
      <td>86</td><td>124</td><td>181</td><td><b>262</b></td><td></td><td></td>
      <td><b>576.4</b></td><td><b>192.1</b></td><td><b>360.3</b></td>
    </tr>
    <tr>
      <td><b>Reise Wagon</b></td>
      <td>79</td><td>105</td><td>140</td><td>191</td><td><b>277</b></td><td></td>
      <td><b>609.4</b></td><td><b>203.1</b></td><td><b>380.9</b></td>
    </tr>
    <tr>
      <td><b>All cheat cars</b></td>
      <td>55</td><td>86</td><td>139</td><td>185</td><td>229</td><td><b>285</b></td>
      <td><b>627.0</b></td><td><b>209.0</b></td><td><b>391.9</b></td>
    </tr>
</table>

Advanced car set: multiply by 1.03.

# Acceleration

`ENGINES.C` defines power curves for each gear for each car as well as automatic shift points.

Under normal conditions, acceleration is capped at 2 Whips/tick for all cars and both car sets except for MAYTE which is uncapped.

See the [**Whiplash Engine Simulator**](https://github.com/ninjatobob/Whiptools/tree/master/EngineSimulator) for the full engine model.

## Automatic shifting

Times are measured by the number of ticks taken to reach or exceed the target speed.

**Normal car set**

<table>
  <tr>
    <th rowspan="2">Car</th>
    <th colspan="3">Zero to (s)</th>
    <th colspan="3">Drag (s)</th>
  </tr>
  <tr>
    <th>60 mph</th>
    <th>100 mph</th>
    <th>V<sub>max</sub></th>
    <th><b>1/8 mi</b></th>
    <th><b>1/4 mi</b></th>
    <th><b>1/2 mi</b></th>
  </tr>
  <tr>
    <td><b>Auto Ariel</b></td>
    <td>4.00</td><td>6.94</td><td>15.81</td><td>7.86</td><td>11.25</td><td>16.33</td>
  </tr>
  <tr>
    <td><b>DeSilva</b></td>
    <td>2.67</td><td>4.42</td><td>11.14</td><td>6.39</td><td>9.36</td><td>14.25</td>
  </tr>
  <tr>
    <td><b>Pulse</b></td>
    <td>4.69</td><td>8.25</td><td>18.14</td><td>8.42</td><td>12.06</td><td>17.39</td>
  </tr>
  <tr>
    <td><b>Global</b></td>
    <td>4.50</td><td>8.11</td><td>18.44</td><td>8.33</td><td>11.97</td><td>17.17</td>
  </tr>
  <tr>
    <td><b>Million Plus</b></td>
    <td>5.14</td><td>9.08</td><td>18.22</td><td>8.83</td><td>12.69</td><td>18.14</td>
  </tr>
  <tr>
    <td><b>Mission</b></td>
    <td>3.36</td><td>6.39</td><td>14.42</td><td>7.33</td><td>10.67</td><td>15.69</td>
  </tr>
  <tr>
    <td><b>Zizin</b></td>
    <td>3.64</td><td>6.50</td><td>15.42</td><td>7.56</td><td>10.86</td><td>15.89</td>
  </tr>
  <tr>
    <td><b>Reise Wagon</b></td>
    <td>6.22</td><td>10.11</td><td>21.53</td><td>9.86</td><td>13.61</td><td>18.81</td>
  </tr>
  <tr>
    <td><b>Godley PLC (MAYTE)</b></td>
    <td>2.56</td><td>4.31</td><td>12.17</td><td>6.19</td><td>9.03</td><td>13.53</td>
  </tr>
  <tr>
    <td><b>Other cheat cars</b></td>
    <td>2.75</td><td>4.47</td><td>12.33</td><td>6.39</td><td>9.22</td><td>13.72</td>
  </tr>
</table>


**Advanced car set**

<table>
  <tr>
    <th rowspan="2">Car</th>
    <th colspan="3">Zero to (s)</th>
    <th colspan="3">Drag (s)</th>
  </tr>
  <tr>
    <th>60 mph</th>
    <th>100 mph</th>
    <th>V<sub>max</sub></th>
    <th><b>1/8 mi</b></th>
    <th><b>1/4 mi</b></th>
    <th><b>1/2 mi</b></th>
  </tr>
  <tr>
    <td><b>Auto Ariel</b></td>
    <td>2.83</td><td>4.64</td><td>10.03</td><td>6.53</td><td>9.31</td><td>13.94</td>
  </tr>
  <tr>
    <td><b>DeSilva</b></td>
    <td>2.58</td><td>4.28</td><td>8.36</td><td>6.19</td><td>8.81</td><td>13.50</td>
  </tr>
  <tr>
    <td><b>Pulse</b></td>
    <td>3.06</td><td>5.39</td><td>11.44</td><td>6.83</td><td>9.81</td><td>14.44</td>
  </tr>
  <tr>
    <td><b>Global</b></td>
    <td>2.92</td><td>5.31</td><td>11.31</td><td>6.78</td><td>9.69</td><td>14.25</td>
  </tr>
  <tr>
    <td><b>Million Plus</b></td>
    <td>3.33</td><td>5.92</td><td>11.64</td><td>7.19</td><td>10.28</td><td>15.03</td>
  </tr>
  <tr>
    <td><b>Mission</b></td>
    <td>2.64</td><td>4.58</td><td>9.44</td><td>6.36</td><td>9.11</td><td>13.75</td>
  </tr>
  <tr>
    <td><b>Zizin</b></td>
    <td>2.67</td><td>4.47</td><td>9.72</td><td>6.39</td><td>9.11</td><td>13.69</td>
  </tr>
  <tr>
    <td><b>Reise Wagon</b></td>
    <td>4.06</td><td>6.64</td><td>12.94</td><td>7.83</td><td>10.78</td><td>15.28</td>
  </tr>
  <tr>
    <td><b>Godley PLC (MAYTE)</b></td>
    <td>1.69</td><td>2.81</td><td>7.53</td><td>5.08</td><td>7.47</td><td>11.67</td>
  </tr>
  <tr>
    <td><b>Other cheat cars</b></td>
    <td>2.58</td><td>4.28</td><td>9.31</td><td>6.19</td><td>8.78</td><td>12.97</td>
  </tr>
</table>

## Optimal shifting

The automatic shift points for each car are set at around 90% of maximum RPM.

The Whiplash Engine Simulator contains preset manual shift points (generally around 50% to 60% of maximum RPM) which improve acceleration performance but may not be globally optimal. The difference is most notable for cars with slower acceleration as demonstrated by the following example.

**Automatic shifting** (Reise Wagon, normal car set)

![Automatic shifting](https://raw.githubusercontent.com/FatalDecomp/Whiptools/refs/heads/master/EngineSimulator/reise-normal-automatic-accel.png)

**"Optimal" shifting** (Reise Wagon, normal car set)

![Optimal shifting](https://raw.githubusercontent.com/FatalDecomp/Whiptools/refs/heads/master/EngineSimulator/reise-normal-manual-accel.png)

This is an improvement of 3.06s for 0-V<sub>max</sub> and 1.78s in the standing half mile.

## Race start

Yes it's rigged. AI cars receive an additional acceleration boost for the first 20 seconds of a race. This is defined as a faster increase of power units per tick, depending on track position:

* Normal car set: 2 for 1st place down to 1 for 16th place, compared to 1 under normal conditions.

* Advanced car set: 3 for 1st place down to 1.5 for 16th place, compared to 1.5 under normal conditions.

In practice, most AI cars will hit the acceleration cap (2 Whips/tick) at the start of a race.

# Coasting

Deceleration in Whips/tick based on each car's $Drag$ coefficient defined in `ENGINES.C`:

* Correct gear: $\\frac{V_{max}}{Drag \\times 256}$

* Low gear (over-rev): $\\frac{V_{max}}{Drag \\times 256} + 1$ and a 1-tick blip at $\\frac{V_{max}}{Drag \\times 256}$ on subsequent downshifts

* Neutral (engine running): 6 except MAYTE which is instant

* Engine stalled (low speed): 1

<table>
  <tr>
    <th rowspan="2">Car</th>
    <th rowspan="2"><i>Drag</i></th>
    <th colspan="2">Coasting decel (Whips/tick)</th>
    <th colspan="3">Coasting V<sub>max</sub>-0 (s)</th>
  </tr>
  <tr>
    <th>Correct gear</th>
    <th>Over-rev</th>
    <th>Correct gear</th>
    <th>Over-rev</th>
    <th>Neutral*</th>
  </tr>
 <tr>
    <td><b>Auto Ariel</b></td>
    <td><b>5.7</b></td><td>0.392</td><td>1.392</td><td>40.5</td><td>11.4</td><td>2.6</td>
  </tr>
  <tr>
    <td><b>DeSilva</b></td>
    <td><b>4.9</b></td><td>0.445</td><td>1.445</td><td>34.8</td><td>10.7</td><td>2.6</td>
  </tr>
  <tr>
    <td><b>Pulse</b></td>
    <td><b>6.2</b></td><td>0.366</td><td>1.366</td><td>44.1</td><td>11.8</td><td>2.7</td>
  </tr>
  <tr>
    <td><b>Global</b></td>
    <td><b>8.0</b></td><td>0.288</td><td>1.288</td><td>56.9</td><td>12.7</td><td>2.7</td>
  </tr>
  <tr>
    <td><b>Million Plus</b></td>
    <td><b>6.6</b></td><td>0.333</td><td>1.333</td><td>46.9</td><td>11.7</td><td>2.6</td>
  </tr>
  <tr>
    <td><b>Mission</b></td>
    <td><b>4.4</b></td><td>0.504</td><td>1.504</td><td>31.3</td><td>10.5</td><td>2.6</td>
  </tr>
  <tr>
    <td><b>Zizin</b></td>
    <td><b>6.6</b></td><td>0.341</td><td>1.341</td><td>46.9</td><td>11.9</td><td>2.7</td>
  </tr>
  <tr>
    <td><b>Reise Wagon</b></td>
    <td><b>9.7</b></td><td>0.245</td><td>1.245</td><td>69.0</td><td>13.6</td><td>2.8</td>
  </tr>
  <tr>
    <td><b>Godley PLC (MAYTE)</b></td>
    <td><b>1.9</b></td><td>1.289</td><td>2.289</td><td>13.5</td><td>7.6</td><td>Instant</td>
  </tr>
  <tr>
    <td><b>Other cheat cars</b></td>
    <td><b>2.9</b></td><td>0.845</td><td>1.845</td><td>20.6</td><td>9.4</td><td>2.9</td>
  </tr>
</table>

*Assuming instant shift to neutral and no stall at low speeds.

# Braking

Deceleration in Whips/tick:

**All cars except MAYTE**

* Correct gear: $min \\{ \\frac{V_{max}}{Drag \\times 36}, 6 \\}$

* Low gear (over-rev): 1 tick of $min \\{ \\frac{V_{max}}{Drag \\times 18}, 6 \\}$ on downshift followed by $min \\{ \\frac{V_{max}}{Drag \\times 18} + 1, 6 \\}$

* Neutral: 6

**Special MAYTE braking**

* Correct gear: $\\frac{V_{max}}{Drag \\times 36}$

* Low gear (over-rev): 1 tick of $\\frac{V_{max}}{Drag \\times 18}$ on downshift followed by $\\frac{V_{max}}{Drag \\times 18} + 1$

* Neutral: Instant stop

Note: $Drag$ = seconds taken to brake to a stop from $V_{max}$ while staying in top gear.

<table>
  <tr>
    <th rowspan="2">Car</th>
    <th rowspan="2"><i>Drag</i></th>
    <th colspan="2">Braking decel (Whips/tick)</th>
    <th colspan="3">Braking V<sub>max</sub>-0 (s)</th>
  </tr>
  <tr>
    <th>Correct gear</th>
    <th>Over-rev</th>
    <th>Correct gear</th>
    <th>Over-rev</th>
    <th>Neutral</th>
  </tr>
  <tr>
    <td><b>Auto Ariel</b></td>
    <td><b>5.7</b></td><td>2.788</td><td>6.000</td><td>5.7</td><td>2.6</td><td>2.6</td>
  </tr>
  <tr>
    <td><b>DeSilva</b></td>
    <td><b>4.9</b></td><td>3.168</td><td>6.000</td><td>4.9</td><td>2.6</td><td>2.6</td>
  </tr>
  <tr>
    <td><b>Pulse</b></td>
    <td><b>6.2</b></td><td>2.602</td><td>6.000</td><td>6.2</td><td>2.7</td><td>2.7</td>
  </tr>
  <tr>
    <td><b>Global</b></td>
    <td><b>8.0</b></td><td>2.047</td><td>5.094</td><td>8.0</td><td>3.2</td><td>2.7</td>
  </tr>
  <tr>
    <td><b>Million Plus</b></td>
    <td><b>6.6</b></td><td>2.370</td><td>5.741</td><td>6.6</td><td>2.7</td><td>2.6</td>
  </tr>
  <tr>
    <td><b>Mission</b></td>
    <td><b>4.4</b></td><td>3.583</td><td>6.000</td><td>4.4</td><td>2.6</td><td>2.6</td>
  </tr>
  <tr>
    <td><b>Zizin</b></td>
    <td><b>6.6</b></td><td>2.426</td><td>5.852</td><td>6.6</td><td>2.7</td><td>2.7</td>
  </tr>
  <tr>
    <td><b>Reise Wagon</b></td>
    <td><b>9.7</b></td><td>1.745</td><td>4.490</td><td>9.7</td><td>3.8</td><td>2.8</td>
  </tr>
  <tr>
    <td><b>Godley PLC (MAYTE)</b></td>
    <td><b>1.9</b></td><td>9.167</td><td>19.333</td><td>1.9</td><td>0.9</td><td>Instant</td>
  </tr>
  <tr>
    <td><b>Other cheat cars</b></td>
    <td><b>2.9</b></td><td>6.000</td><td>6.000</td><td>2.9</td><td>2.9</td><td>2.9</td>
  </tr>
</table>

For optimal braking performance, the Global, Million Plus, Zizin and Reise Wagon should be shifted into neutral as quickly as possible. The Auto Ariel, DeSilva, Pulse and Mission can just be shifted into a lower gear.