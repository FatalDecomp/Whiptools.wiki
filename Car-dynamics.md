Datamined from [ROLLER](https://github.com/FatalDecomp/ROLLER).

Game engine runs at 36 Hz (before any speed up cheats).

# Speed unit conversion

`ENGINES.C` defines max speed constants for each gear for each car. `CAR.C` converts these into units used by the handling engine (`CONTROL.C`) and track files by multiplying them by 2.2 (let's call these "**Whips**").

`FUNC2.C` converts Whips into mph and km/h which are displayed in the UI.

* mph $= Whips / 3$

* km/h $= Whips \\times 0.625$

Note: 1 mph = 1.875 km/h in the Whiplashverse.

# Gear speeds

## Max speeds in each gear
Normal car set:
<table>
  <tbody>
    <tr>
      <th rowspan="2">Car</th>
      <th colspan="6">Max speed constant for each gear</th>
      <th colspan="3">Vmax</th>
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
  </tbody>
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