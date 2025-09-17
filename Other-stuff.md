Datamined from [ROLLER](https://github.com/FatalDecomp/ROLLER).

Game engine runs at 36 Hz (before any speed up cheats).

# Speed unit conversion

`ENGINES.C` defines the max speed in each gear for each car ($EngineSpeed$).

`CAR.C` converts $EngineSpeed$ into $WorldSpeed$ which is used in the handling code (`CONTROL.C`) as well as .TRK files.

* $WorldSpeed = EngineSpeed \\times 2.2$

`FUNC2.C` converts $WorldSpeed$ into mph and km/h which are displayed in the UI.

* mph $= WorldSpeed / 3$

* km/h $= WorldSpeed \\times 0.625$

Note: 1 mph = 1.875 km/h in the Whiplashverse.

# Car stats

## Max speeds in each gear
Normal car set:
<table>
  <tr>
    <th rowspan="2">Car</th>
    <th colspan="6">Max speed in each gear (<i>EngineSpeed</i>)</th>
    <th colspan="6">Max speed in each gear (mph)</th>
  </tr>
  <tr>
    <th>1</th><th>2</th><th>3</th><th>4</th><th>5</th><th>6</th>
    <th>1</th><th>2</th><th>3</th><th>4</th><th>5</th><th>6</th>
  </tr>
  <tr>
    <td><b>Auto Ariel</b></td>
    <td>48</td><td>69</td><td>106</td><td>153</td><td>199</td><td><b>260</b></td>
    <td>35.2</td><td>50.6</td><td>77.7</td><td>112.2</td><td>145.9</td><td><b>190.7</b></td>
  </tr>
  <tr>
    <td><b>DeSilva</b></td>
    <td>51</td><td>91</td><td>130</td><td>170</td><td>209</td><td><b>254</b></td>
    <td>37.4</td><td>66.7</td><td>95.3</td><td>124.7</td><td>153.3</td><td><b>186.3</b></td>
  </tr>
  <tr>
    <td><b>Pulse</b></td>
    <td>53</td><td>79</td><td>113</td><td>153</td><td>200</td><td><b>264</b></td>
    <td>38.9</td><td>57.9</td><td>82.9</td><td>112.2</td><td>146.7</td><td><b>193.6</b></td>
  </tr>
  <tr>
    <td><b>Global</b></td>
    <td>76</td><td>104</td><td>145</td><td>202</td><td><b>268</b></td><td></td>
    <td>55.7</td><td>76.3</td><td>106.3</td><td>148.1</td><td><b>196.5</b></td><td></td>
  </tr>
  <tr>
    <td><b>Million Plus</b></td>
    <td>38</td><td>64</td><td>95</td><td>139</td><td>183</td><td><b>256</b></td>
    <td>27.9</td><td>46.9</td><td>69.7</td><td>101.9</td><td>134.2</td><td><b>187.7</b></td>
  </tr>
  <tr>
    <td><b>Mission</b></td>
    <td>59</td><td>81</td><td>113</td><td>151</td><td>199</td><td><b>258</b></td>
    <td>43.3</td><td>59.4</td><td>82.9</td><td>110.7</td><td>145.9</td><td><b>189.2</b></td>
  </tr>
  <tr>
    <td><b>Zizin</b></td>
    <td>86</td><td>124</td><td>181</td><td><b>262</b></td><td></td><td></td>
    <td>63.1</td><td>90.9</td><td>132.7</td><td><b>192.1</b></td><td></td><td></td>
  </tr>
  <tr>
    <td><b>Reise Wagon</b></td>
    <td>79</td><td>105</td><td>140</td><td>191</td><td><b>277</b></td><td></td>
    <td>57.9</td><td>77.0</td><td>102.7</td><td>140.1</td><td><b>203.1</b></td><td></td>
  </tr>
  <tr>
    <td><b>All cheat cars</b></td>
    <td>55</td><td>86</td><td>139</td><td>185</td><td>229</td><td><b>285</b></td>
    <td>40.3</td><td>63.1</td><td>101.9</td><td>135.7</td><td>167.9</td><td><b>209.0</b></td>
  </tr>
</table>

Advanced car set: multiply by 1.03.

## Deceleration

`ENGINES.C` contains each car's $Drag$ coefficient.

Deceleration per tick (1/36s):

* Coasting in gear: $\\frac{V_{max}}{Drag \\times 256}$

* Coasting in neutral: $\\frac{V_{max}}{Drag \\times 256} \\times 6$

* Coasting off-road (in gear or neutral): $\\frac{V_{max}}{Drag \\times 256} \\times 16$

* Braking: $\\frac{V_{max}}{Drag \\times 36}$

* Braking off-road: $\\frac{V_{max}}{Drag \\times 36} \\times 3$

Note: $Drag$ is equivalent to the number of seconds it takes to brake to a stop from $V_{max}$ while staying in top gear.

<table>
  <tr>
    <th rowspan="2">Car</th>
    <th rowspan="2"><i>Drag</i></th>
    <th colspan="3">Decel (mph/s)</th>
    <th colspan="3">Vmax-0 (s)</th>
  </tr>
  <tr>
    <th>Coast in gear</th>
    <th>Coast in neutral</th>
    <th>Brake in top gear</th>
    <th>Coast in gear</th>
    <th>Coast in neutral*</th>
    <th>Brake in top gear</th>
  </tr>
  <tr>
    <td><b>Auto Ariel</b></td>
    <td>5.7</td><td>4.7</td><td>28.2</td><td>33.5</td>
    <td>40.5</td><td>6.8</td><td>5.7</td>
  </tr>
  <tr>
    <td><b>DeSilva</b></td>
    <td>4.9</td><td>5.3</td><td>32.1</td><td>38.0</td>
    <td>34.8</td><td>5.8</td><td>4.9</td>
  </tr>
  <tr>
    <td><b>Pulse</b></td>
    <td>6.2</td><td>4.4</td><td>26.3</td><td>31.2</td>
    <td>44.1</td><td>7.3</td><td>6.2</td>
  </tr>
  <tr>
    <td><b>Global</b></td>
    <td>8.0</td><td>3.5</td><td>20.7</td><td>24.6</td>
    <td>56.9</td><td>9.5</td><td>8.0</td>
  </tr>
  <tr>
    <td><b>Million Plus</b></td>
    <td>6.6</td><td>4.0</td><td>24.0</td><td>28.4</td>
    <td>46.9</td><td>7.8</td><td>6.6</td>
  </tr>
  <tr>
    <td><b>Mission</b></td>
    <td>4.4</td><td>6.0</td><td>36.3</td><td>43.0</td>
    <td>31.3</td><td>5.2</td><td>4.4</td>
  </tr>
  <tr>
    <td><b>Zizin</b></td>
    <td>6.6</td><td>4.1</td><td>24.6</td><td>29.1</td>
    <td>46.9</td><td>7.8</td><td>6.6</td>
  </tr>
  <tr>
    <td><b>Reise Wagon</b></td>
    <td>9.7</td><td>2.9</td><td>17.7</td><td>20.9</td>
    <td>69.0</td><td>11.5</td><td>9.7</td>
  </tr>
  <tr>
    <td><b>Godley PLC (MAYTE)</b></td>
    <td>1.9</td><td>15.5</td><td>92.8</td><td>110.0</td>
    <td>13.5</td><td>2.3</td><td>1.9</td>
  </tr>
  <tr>
    <td><b>Other cheat cars</b></td>
    <td>2.9</td><td>10.1</td><td>60.8</td><td>72.1</td>
    <td>20.6</td><td>3.4</td><td>2.9</td>
  </tr>
</table>

*Theoretical assuming engine doesn't cut out.

# Audio speed triggers

## Tsunami Twister

<table>
  <tr>
    <th>Audio</th>
    <th><i>WorldSpeed</i></th>
    <th>mph</th>
    <th>km/h</th>
  </tr>
  <tr>
    <td><b>TOOSLOW</b> &lt;</td>
    <td>440</td><td>147</td><td>275</td>
  </tr>
  <tr>
    <td><b>TOOFAST</b> &gt;</td>
    <td>500</td><td>167</td><td>313</td>
  </tr>
  <tr>
    <td><b>AAARG</b> / <b>YEAHHAH</b> cutoff</td>
    <td>260</td><td>87</td><td>163</td>
  </tr>
</table>

## Fly By

<table>
  <tr>
    <th>Audio</th>
    <th><i>WorldSpeed</i></th>
    <th>mph</th>
    <th>km/h</th>
  </tr>
  <tr>
    <td><b>CORKCOME</b> &gt;</td>
    <td>300</td><td>100</td><td>188</td>
  </tr>
  <tr>
    <td><b>YEAHHAH</b> &gt;</td>
    <td>300</td><td>100</td><td>188</td>
  </tr>
  <tr>
    <td><b>AAARG</b> &lt;</td>
    <td>150</td><td>50</td><td>94</td>
  </tr>
</table>
