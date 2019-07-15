<strong>Spectral Energy Distributions of our MarS models</strong>

The spectral energy distributions (SEDs) can be downloaded in a zip-file from this <a title="MarS" href="https://github.com/Astro-SMG/SSP_models_in_the_NIR/blob/master/MarS.zip">link</a> in ascii format.
The nomenclature of each SED is as follows: 
isochrone_IMF_sed_XXXX_H_Z_X.XXXXXXXXX_Tg_XX.XXXXXXXe+XX.fits - where XXXX tells whether those models contain C-stars or no (COMBO or NOCS respectively), H is the spectral band in which normalization occurred, Z_X.XXXXXXXXX is the metallicity in terms of Z and Tg_XX.XXXXXXXe+XX is the age in years.
&nbsp;

Each set of models contains
MarS - 96 SEDs
GirS - 96 SEDs
BaSS - 116 SEDs

This is an example header for each SED:

#SIMPLE  =                    T / Tue Jun 02 08:48:18 2015      
#BITPIX  =                  -32 / Number of bits per data pixel                  
#NAXIS   =                    1 / Number of data axes                            
#NAXIS1  =                 15000 /
#XUNITS  = 'um      '           / Wavelength Units                               
#YUNITS  = 'Lsun Msun-1 um-1'           / Flux Units                                     
#WAVETYPE= 'Vacuum  '           / Wavelength Type                                
#MINWAVE =             0.93531400 / Minimum wavelength (um)                        
#MAXWAVE =            2.4107417 / Maximum wavelength (um)                        
                                     
#END                                                                             
#=====================================================================
#Wavelength (microns)  Flux (Lsun Msun-1 um-1)
#=====================================================================

For further information, please refer to <a title="Paper II" href="https://ui.adsabs.harvard.edu/abs/2015A%26A...582A..97M/abstract">Paper II</a> and if a different format is needed, please <a href="mailto:s.menesesgoytia@gmail.com?subject=SEDs_format">contact me</a>.
&nbsp;

<strong>Integrated colours and line-strength indices from our models</strong>

These are the integrated colours and the line strength indices from the Spectral Energy Distributions of the our Single Stellar Population. The SEDs were convolved to a velocity dispersion of 350 km s<sup>-1</sup> before calculating indices.
<table border="1" cellpadding="3"><caption><strong>Table B.1:</strong> Integrated colours and abundances for the MarS models as a function of age and metallicity</caption>
<tbody>
<tr>
<td align="RIGHT"><strong>Age (Gyr)</strong></td>
<td align="RIGHT"><strong>[Z/Z<sub>☉</sub>]</strong></td>
<td align="RIGHT"><strong>(J-K)</strong></td>
<td align="RIGHT"><strong>(J-H)</strong></td>
<td align="RIGHT"><strong>(H-K)</strong></td>
<td align="RIGHT"><strong>Na I (Å)</strong></td>
<td align="RIGHT"><strong>Fe I (Å)</strong></td>
<td align="RIGHT"><strong>Ca I (Å)</strong></td>
<td align="RIGHT"><strong>Mg I (Å)</strong></td>
<td align="RIGHT"><strong>D<sub>CO</sub> (mag)</strong></td>
</tr>
<tr>
<td align="RIGHT"></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td align="RIGHT">1.00</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.987</td>
<td align="RIGHT">0.700</td>
<td align="RIGHT">0.287</td>
<td align="RIGHT">2.290</td>
<td align="RIGHT">1.412</td>
<td align="RIGHT">2.129</td>
<td align="RIGHT">0.028</td>
<td align="RIGHT">1.190</td>
</tr>
<tr>
<td align="RIGHT">1.12</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">1.004</td>
<td align="RIGHT">0.716</td>
<td align="RIGHT">0.288</td>
<td align="RIGHT">2.361</td>
<td align="RIGHT">1.443</td>
<td align="RIGHT">2.200</td>
<td align="RIGHT">0.048</td>
<td align="RIGHT">1.200</td>
</tr>
<tr>
<td align="RIGHT">1.25</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">1.014</td>
<td align="RIGHT">0.723</td>
<td align="RIGHT">0.290</td>
<td align="RIGHT">2.290</td>
<td align="RIGHT">1.430</td>
<td align="RIGHT">2.139</td>
<td align="RIGHT">0.040</td>
<td align="RIGHT">1.194</td>
</tr>
<tr>
<td align="RIGHT">1.41</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.996</td>
<td align="RIGHT">0.732</td>
<td align="RIGHT">0.264</td>
<td align="RIGHT">2.225</td>
<td align="RIGHT">1.333</td>
<td align="RIGHT">2.145</td>
<td align="RIGHT">0.127</td>
<td align="RIGHT">1.200</td>
</tr>
<tr>
<td align="RIGHT">1.58</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">1.054</td>
<td align="RIGHT">0.787</td>
<td align="RIGHT">0.266</td>
<td align="RIGHT">2.686</td>
<td align="RIGHT">1.546</td>
<td align="RIGHT">2.533</td>
<td align="RIGHT">0.104</td>
<td align="RIGHT">1.242</td>
</tr>
<tr>
<td align="RIGHT">1.77</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">1.012</td>
<td align="RIGHT">0.755</td>
<td align="RIGHT">0.256</td>
<td align="RIGHT">2.657</td>
<td align="RIGHT">1.518</td>
<td align="RIGHT">2.471</td>
<td align="RIGHT">0.090</td>
<td align="RIGHT">1.233</td>
</tr>
<tr>
<td align="RIGHT">1.99</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.982</td>
<td align="RIGHT">0.737</td>
<td align="RIGHT">0.245</td>
<td align="RIGHT">2.548</td>
<td align="RIGHT">1.436</td>
<td align="RIGHT">2.382</td>
<td align="RIGHT">0.118</td>
<td align="RIGHT">1.227</td>
</tr>
<tr>
<td align="RIGHT">2.23</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.962</td>
<td align="RIGHT">0.726</td>
<td align="RIGHT">0.235</td>
<td align="RIGHT">2.500</td>
<td align="RIGHT">1.401</td>
<td align="RIGHT">2.349</td>
<td align="RIGHT">0.125</td>
<td align="RIGHT">1.223</td>
</tr>
<tr>
<td align="RIGHT">2.51</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.935</td>
<td align="RIGHT">0.703</td>
<td align="RIGHT">0.231</td>
<td align="RIGHT">2.349</td>
<td align="RIGHT">1.281</td>
<td align="RIGHT">2.235</td>
<td align="RIGHT">0.157</td>
<td align="RIGHT">1.212</td>
</tr>
<tr>
<td align="RIGHT">2.81</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.914</td>
<td align="RIGHT">0.690</td>
<td align="RIGHT">0.224</td>
<td align="RIGHT">2.282</td>
<td align="RIGHT">1.233</td>
<td align="RIGHT">2.188</td>
<td align="RIGHT">0.174</td>
<td align="RIGHT">1.209</td>
</tr>
<tr>
<td align="RIGHT">3.16</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.908</td>
<td align="RIGHT">0.685</td>
<td align="RIGHT">0.223</td>
<td align="RIGHT">2.262</td>
<td align="RIGHT">1.208</td>
<td align="RIGHT">2.179</td>
<td align="RIGHT">0.186</td>
<td align="RIGHT">1.208</td>
</tr>
<tr>
<td align="RIGHT">3.54</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.902</td>
<td align="RIGHT">0.678</td>
<td align="RIGHT">0.223</td>
<td align="RIGHT">2.176</td>
<td align="RIGHT">1.138</td>
<td align="RIGHT">2.139</td>
<td align="RIGHT">0.220</td>
<td align="RIGHT">1.205</td>
</tr>
<tr>
<td align="RIGHT">3.98</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.906</td>
<td align="RIGHT">0.684</td>
<td align="RIGHT">0.222</td>
<td align="RIGHT">2.243</td>
<td align="RIGHT">1.189</td>
<td align="RIGHT">2.174</td>
<td align="RIGHT">0.197</td>
<td align="RIGHT">1.209</td>
</tr>
<tr>
<td align="RIGHT">4.46</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.848</td>
<td align="RIGHT">0.644</td>
<td align="RIGHT">0.204</td>
<td align="RIGHT">2.014</td>
<td align="RIGHT">1.014</td>
<td align="RIGHT">2.009</td>
<td align="RIGHT">0.250</td>
<td align="RIGHT">1.195</td>
</tr>
<tr>
<td align="RIGHT">5.01</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.840</td>
<td align="RIGHT">0.640</td>
<td align="RIGHT">0.200</td>
<td align="RIGHT">1.985</td>
<td align="RIGHT">0.990</td>
<td align="RIGHT">1.984</td>
<td align="RIGHT">0.264</td>
<td align="RIGHT">1.194</td>
</tr>
<tr>
<td align="RIGHT">5.62</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.835</td>
<td align="RIGHT">0.634</td>
<td align="RIGHT">0.201</td>
<td align="RIGHT">1.969</td>
<td align="RIGHT">0.959</td>
<td align="RIGHT">1.963</td>
<td align="RIGHT">0.268</td>
<td align="RIGHT">1.190</td>
</tr>
<tr>
<td align="RIGHT">6.31</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.833</td>
<td align="RIGHT">0.633</td>
<td align="RIGHT">0.199</td>
<td align="RIGHT">1.946</td>
<td align="RIGHT">0.939</td>
<td align="RIGHT">1.944</td>
<td align="RIGHT">0.270</td>
<td align="RIGHT">1.188</td>
</tr>
<tr>
<td align="RIGHT">7.08</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.830</td>
<td align="RIGHT">0.631</td>
<td align="RIGHT">0.198</td>
<td align="RIGHT">1.935</td>
<td align="RIGHT">0.921</td>
<td align="RIGHT">1.931</td>
<td align="RIGHT">0.273</td>
<td align="RIGHT">1.186</td>
</tr>
<tr>
<td align="RIGHT">7.94</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.824</td>
<td align="RIGHT">0.628</td>
<td align="RIGHT">0.195</td>
<td align="RIGHT">1.917</td>
<td align="RIGHT">0.900</td>
<td align="RIGHT">1.917</td>
<td align="RIGHT">0.276</td>
<td align="RIGHT">1.183</td>
</tr>
<tr>
<td align="RIGHT">8.91</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.822</td>
<td align="RIGHT">0.626</td>
<td align="RIGHT">0.196</td>
<td align="RIGHT">1.911</td>
<td align="RIGHT">0.880</td>
<td align="RIGHT">1.904</td>
<td align="RIGHT">0.278</td>
<td align="RIGHT">1.182</td>
</tr>
<tr>
<td align="RIGHT">10.00</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.828</td>
<td align="RIGHT">0.628</td>
<td align="RIGHT">0.199</td>
<td align="RIGHT">1.922</td>
<td align="RIGHT">0.879</td>
<td align="RIGHT">1.908</td>
<td align="RIGHT">0.280</td>
<td align="RIGHT">1.181</td>
</tr>
<tr>
<td align="RIGHT">11.22</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.827</td>
<td align="RIGHT">0.627</td>
<td align="RIGHT">0.199</td>
<td align="RIGHT">1.930</td>
<td align="RIGHT">0.869</td>
<td align="RIGHT">1.909</td>
<td align="RIGHT">0.282</td>
<td align="RIGHT">1.180</td>
</tr>
<tr>
<td align="RIGHT">12.59</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.822</td>
<td align="RIGHT">0.624</td>
<td align="RIGHT">0.197</td>
<td align="RIGHT">1.910</td>
<td align="RIGHT">0.840</td>
<td align="RIGHT">1.887</td>
<td align="RIGHT">0.284</td>
<td align="RIGHT">1.177</td>
</tr>
<tr>
<td align="RIGHT">14.13</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.815</td>
<td align="RIGHT">0.620</td>
<td align="RIGHT">0.195</td>
<td align="RIGHT">1.898</td>
<td align="RIGHT">0.820</td>
<td align="RIGHT">1.873</td>
<td align="RIGHT">0.291</td>
<td align="RIGHT">1.175</td>
</tr>
<tr>
<td align="RIGHT"><strong>Age (Gyr)</strong></td>
<td align="RIGHT"><strong>[Z/Z<sub>☉</sub>]</strong></td>
<td align="RIGHT"><strong>(J-K)</strong></td>
<td align="RIGHT"><strong>(J-H)</strong></td>
<td align="RIGHT"><strong>(H-K)</strong></td>
<td align="RIGHT"><strong>Na I (Å)</strong></td>
<td align="RIGHT"><strong>Fe I (Å)</strong></td>
<td align="RIGHT"><strong>Ca I (Å)</strong></td>
<td align="RIGHT"><strong>Mg I (Å)</strong></td>
<td align="RIGHT"><strong>D<sub>CO</sub> (mag)</strong></td>
</tr>
<tr>
<td align="RIGHT">1.00</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">1.170</td>
<td align="RIGHT">0.804</td>
<td align="RIGHT">0.365</td>
<td align="RIGHT">2.414</td>
<td align="RIGHT">1.668</td>
<td align="RIGHT">2.196</td>
<td align="RIGHT">−0.117</td>
<td align="RIGHT">1.180</td>
</tr>
<tr>
<td align="RIGHT">1.12</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">1.134</td>
<td align="RIGHT">0.787</td>
<td align="RIGHT">0.346</td>
<td align="RIGHT">2.379</td>
<td align="RIGHT">1.600</td>
<td align="RIGHT">2.201</td>
<td align="RIGHT">−0.073</td>
<td align="RIGHT">1.184</td>
</tr>
<tr>
<td align="RIGHT">1.25</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">1.110</td>
<td align="RIGHT">0.781</td>
<td align="RIGHT">0.328</td>
<td align="RIGHT">2.323</td>
<td align="RIGHT">1.526</td>
<td align="RIGHT">2.189</td>
<td align="RIGHT">-0.026</td>
<td align="RIGHT">1.187</td>
</tr>
<tr>
<td align="RIGHT">1.41</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">1.057</td>
<td align="RIGHT">0.775</td>
<td align="RIGHT">0.282</td>
<td align="RIGHT">2.247</td>
<td align="RIGHT">1.427</td>
<td align="RIGHT">2.199</td>
<td align="RIGHT">0.072</td>
<td align="RIGHT">1.198</td>
</tr>
<tr>
<td align="RIGHT">1.58</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">1.044</td>
<td align="RIGHT">0.773</td>
<td align="RIGHT">0.270</td>
<td align="RIGHT">2.391</td>
<td align="RIGHT">1.297</td>
<td align="RIGHT">2.450</td>
<td align="RIGHT">0.219</td>
<td align="RIGHT">1.229</td>
</tr>
<tr>
<td align="RIGHT">1.77</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.998</td>
<td align="RIGHT">0.743</td>
<td align="RIGHT">0.254</td>
<td align="RIGHT">2.244</td>
<td align="RIGHT">1.184</td>
<td align="RIGHT">2.324</td>
<td align="RIGHT">0.248</td>
<td align="RIGHT">1.217</td>
</tr>
<tr>
<td align="RIGHT">1.99</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.986</td>
<td align="RIGHT">0.736</td>
<td align="RIGHT">0.249</td>
<td align="RIGHT">2.237</td>
<td align="RIGHT">1.183</td>
<td align="RIGHT">2.303</td>
<td align="RIGHT">0.243</td>
<td align="RIGHT">1.215</td>
</tr>
<tr>
<td align="RIGHT">2.23</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.970</td>
<td align="RIGHT">0.729</td>
<td align="RIGHT">0.241</td>
<td align="RIGHT">2.215</td>
<td align="RIGHT">1.168</td>
<td align="RIGHT">2.281</td>
<td align="RIGHT">0.247</td>
<td align="RIGHT">1.214</td>
</tr>
<tr>
<td align="RIGHT">2.51</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.977</td>
<td align="RIGHT">0.731</td>
<td align="RIGHT">0.245</td>
<td align="RIGHT">2.194</td>
<td align="RIGHT">1.139</td>
<td align="RIGHT">2.290</td>
<td align="RIGHT">0.260</td>
<td align="RIGHT">1.212</td>
</tr>
<tr>
<td align="RIGHT">2.81</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.958</td>
<td align="RIGHT">0.720</td>
<td align="RIGHT">0.238</td>
<td align="RIGHT">2.174</td>
<td align="RIGHT">1.129</td>
<td align="RIGHT">2.249</td>
<td align="RIGHT">0.255</td>
<td align="RIGHT">1.209</td>
</tr>
<tr>
<td align="RIGHT">3.16</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.928</td>
<td align="RIGHT">0.704</td>
<td align="RIGHT">0.223</td>
<td align="RIGHT">2.119</td>
<td align="RIGHT">1.091</td>
<td align="RIGHT">2.189</td>
<td align="RIGHT">0.265</td>
<td align="RIGHT">1.204</td>
</tr>
<tr>
<td align="RIGHT">3.54</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.918</td>
<td align="RIGHT">0.698</td>
<td align="RIGHT">0.219</td>
<td align="RIGHT">2.105</td>
<td align="RIGHT">1.078</td>
<td align="RIGHT">2.169</td>
<td align="RIGHT">0.270</td>
<td align="RIGHT">1.203</td>
</tr>
<tr>
<td align="RIGHT">3.98</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.911</td>
<td align="RIGHT">0.694</td>
<td align="RIGHT">0.216</td>
<td align="RIGHT">2.110</td>
<td align="RIGHT">1.074</td>
<td align="RIGHT">2.162</td>
<td align="RIGHT">0.265</td>
<td align="RIGHT">1.202</td>
</tr>
<tr>
<td align="RIGHT">4.46</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.906</td>
<td align="RIGHT">0.693</td>
<td align="RIGHT">0.213</td>
<td align="RIGHT">2.091</td>
<td align="RIGHT">1.054</td>
<td align="RIGHT">2.148</td>
<td align="RIGHT">0.270</td>
<td align="RIGHT">1.200</td>
</tr>
<tr>
<td align="RIGHT">5.01</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.908</td>
<td align="RIGHT">0.693</td>
<td align="RIGHT">0.215</td>
<td align="RIGHT">2.100</td>
<td align="RIGHT">1.044</td>
<td align="RIGHT">2.149</td>
<td align="RIGHT">0.275</td>
<td align="RIGHT">1.199</td>
</tr>
<tr>
<td align="RIGHT">5.62</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.904</td>
<td align="RIGHT">0.690</td>
<td align="RIGHT">0.213</td>
<td align="RIGHT">2.097</td>
<td align="RIGHT">1.034</td>
<td align="RIGHT">2.142</td>
<td align="RIGHT">0.275</td>
<td align="RIGHT">1.197</td>
</tr>
<tr>
<td align="RIGHT">6.31</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.894</td>
<td align="RIGHT">0.683</td>
<td align="RIGHT">0.211</td>
<td align="RIGHT">2.088</td>
<td align="RIGHT">1.004</td>
<td align="RIGHT">2.127</td>
<td align="RIGHT">0.277</td>
<td align="RIGHT">1.193</td>
</tr>
<tr>
<td align="RIGHT">7.08</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.896</td>
<td align="RIGHT">0.684</td>
<td align="RIGHT">0.212</td>
<td align="RIGHT">2.088</td>
<td align="RIGHT">0.993</td>
<td align="RIGHT">2.127</td>
<td align="RIGHT">0.279</td>
<td align="RIGHT">1.192</td>
</tr>
<tr>
<td align="RIGHT">7.94</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.894</td>
<td align="RIGHT">0.682</td>
<td align="RIGHT">0.211</td>
<td align="RIGHT">2.091</td>
<td align="RIGHT">0.983</td>
<td align="RIGHT">2.119</td>
<td align="RIGHT">0.282</td>
<td align="RIGHT">1.190</td>
</tr>
<tr>
<td align="RIGHT">8.91</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.890</td>
<td align="RIGHT">0.680</td>
<td align="RIGHT">0.210</td>
<td align="RIGHT">2.083</td>
<td align="RIGHT">0.968</td>
<td align="RIGHT">2.112</td>
<td align="RIGHT">0.287</td>
<td align="RIGHT">1.189</td>
</tr>
<tr>
<td align="RIGHT">10.00</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.892</td>
<td align="RIGHT">0.681</td>
<td align="RIGHT">0.211</td>
<td align="RIGHT">2.093</td>
<td align="RIGHT">0.958</td>
<td align="RIGHT">2.114</td>
<td align="RIGHT">0.286</td>
<td align="RIGHT">1.188</td>
</tr>
<tr>
<td align="RIGHT">11.22</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.894</td>
<td align="RIGHT">0.681</td>
<td align="RIGHT">0.212</td>
<td align="RIGHT">2.099</td>
<td align="RIGHT">0.948</td>
<td align="RIGHT">2.120</td>
<td align="RIGHT">0.293</td>
<td align="RIGHT">1.187</td>
</tr>
<tr>
<td align="RIGHT">12.59</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.887</td>
<td align="RIGHT">0.678</td>
<td align="RIGHT">0.209</td>
<td align="RIGHT">2.110</td>
<td align="RIGHT">0.937</td>
<td align="RIGHT">2.120</td>
<td align="RIGHT">0.292</td>
<td align="RIGHT">1.185</td>
</tr>
<tr>
<td align="RIGHT">14.13</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.885</td>
<td align="RIGHT">0.677</td>
<td align="RIGHT">0.208</td>
<td align="RIGHT">2.109</td>
<td align="RIGHT">0.922</td>
<td align="RIGHT">2.117</td>
<td align="RIGHT">0.294</td>
<td align="RIGHT">1.184</td>
</tr>
<tr>
<td align="RIGHT"><strong>Age (Gyr)</strong></td>
<td align="RIGHT"><strong>[Z/Z<sub>☉</sub>]</strong></td>
<td align="RIGHT"><strong>(J-K)</strong></td>
<td align="RIGHT"><strong>(J-H)</strong></td>
<td align="RIGHT"><strong>(H-K)</strong></td>
<td align="RIGHT"><strong>Na I (Å)</strong></td>
<td align="RIGHT"><strong>Fe I (Å)</strong></td>
<td align="RIGHT"><strong>Ca I (Å)</strong></td>
<td align="RIGHT"><strong>Mg I (Å)</strong></td>
<td align="RIGHT"><strong>D<sub>CO</sub> (mag)</strong></td>
</tr>
<tr>
<td align="RIGHT">1.00</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">1.120</td>
<td align="RIGHT">0.783</td>
<td align="RIGHT">0.337</td>
<td align="RIGHT">2.207</td>
<td align="RIGHT">1.301</td>
<td align="RIGHT">2.158</td>
<td align="RIGHT">0.062</td>
<td align="RIGHT">1.185</td>
</tr>
<tr>
<td align="RIGHT">1.12</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">1.128</td>
<td align="RIGHT">0.788</td>
<td align="RIGHT">0.340</td>
<td align="RIGHT">2.246</td>
<td align="RIGHT">1.341</td>
<td align="RIGHT">2.174</td>
<td align="RIGHT">0.057</td>
<td align="RIGHT">1.185</td>
</tr>
<tr>
<td align="RIGHT">1.25</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">1.140</td>
<td align="RIGHT">0.795</td>
<td align="RIGHT">0.345</td>
<td align="RIGHT">2.248</td>
<td align="RIGHT">1.319</td>
<td align="RIGHT">2.205</td>
<td align="RIGHT">0.046</td>
<td align="RIGHT">1.186</td>
</tr>
<tr>
<td align="RIGHT">1.41</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">1.148</td>
<td align="RIGHT">0.802</td>
<td align="RIGHT">0.346</td>
<td align="RIGHT">2.239</td>
<td align="RIGHT">1.289</td>
<td align="RIGHT">2.221</td>
<td align="RIGHT">0.064</td>
<td align="RIGHT">1.187</td>
</tr>
<tr>
<td align="RIGHT">1.58</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">1.107</td>
<td align="RIGHT">0.803</td>
<td align="RIGHT">0.304</td>
<td align="RIGHT">2.224</td>
<td align="RIGHT">1.122</td>
<td align="RIGHT">2.406</td>
<td align="RIGHT">0.327</td>
<td align="RIGHT">1.227</td>
</tr>
<tr>
<td align="RIGHT">1.77</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">1.067</td>
<td align="RIGHT">0.782</td>
<td align="RIGHT">0.284</td>
<td align="RIGHT">2.229</td>
<td align="RIGHT">1.143</td>
<td align="RIGHT">2.376</td>
<td align="RIGHT">0.323</td>
<td align="RIGHT">1.224</td>
</tr>
<tr>
<td align="RIGHT">1.99</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">1.046</td>
<td align="RIGHT">0.768</td>
<td align="RIGHT">0.278</td>
<td align="RIGHT">2.197</td>
<td align="RIGHT">1.112</td>
<td align="RIGHT">2.349</td>
<td align="RIGHT">0.338</td>
<td align="RIGHT">1.218</td>
</tr>
<tr>
<td align="RIGHT">2.23</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">1.036</td>
<td align="RIGHT">0.761</td>
<td align="RIGHT">0.275</td>
<td align="RIGHT">2.170</td>
<td align="RIGHT">1.077</td>
<td align="RIGHT">2.310</td>
<td align="RIGHT">0.352</td>
<td align="RIGHT">1.213</td>
</tr>
<tr>
<td align="RIGHT">2.51</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">1.030</td>
<td align="RIGHT">0.760</td>
<td align="RIGHT">0.270</td>
<td align="RIGHT">2.197</td>
<td align="RIGHT">1.106</td>
<td align="RIGHT">2.315</td>
<td align="RIGHT">0.348</td>
<td align="RIGHT">1.213</td>
</tr>
<tr>
<td align="RIGHT">2.81</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">1.025</td>
<td align="RIGHT">0.755</td>
<td align="RIGHT">0.270</td>
<td align="RIGHT">2.149</td>
<td align="RIGHT">1.060</td>
<td align="RIGHT">2.264</td>
<td align="RIGHT">0.370</td>
<td align="RIGHT">1.211</td>
</tr>
<tr>
<td align="RIGHT">3.16</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">1.009</td>
<td align="RIGHT">0.746</td>
<td align="RIGHT">0.263</td>
<td align="RIGHT">2.128</td>
<td align="RIGHT">1.032</td>
<td align="RIGHT">2.224</td>
<td align="RIGHT">0.378</td>
<td align="RIGHT">1.207</td>
</tr>
<tr>
<td align="RIGHT">3.54</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">1.024</td>
<td align="RIGHT">0.757</td>
<td align="RIGHT">0.267</td>
<td align="RIGHT">2.183</td>
<td align="RIGHT">1.063</td>
<td align="RIGHT">2.279</td>
<td align="RIGHT">0.368</td>
<td align="RIGHT">1.208</td>
</tr>
<tr>
<td align="RIGHT">3.98</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">1.015</td>
<td align="RIGHT">0.750</td>
<td align="RIGHT">0.264</td>
<td align="RIGHT">2.157</td>
<td align="RIGHT">1.030</td>
<td align="RIGHT">2.242</td>
<td align="RIGHT">0.383</td>
<td align="RIGHT">1.204</td>
</tr>
<tr>
<td align="RIGHT">4.46</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">1.006</td>
<td align="RIGHT">0.744</td>
<td align="RIGHT">0.262</td>
<td align="RIGHT">2.142</td>
<td align="RIGHT">1.010</td>
<td align="RIGHT">2.222</td>
<td align="RIGHT">0.392</td>
<td align="RIGHT">1.202</td>
</tr>
<tr>
<td align="RIGHT">5.01</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">1.004</td>
<td align="RIGHT">0.743</td>
<td align="RIGHT">0.261</td>
<td align="RIGHT">2.147</td>
<td align="RIGHT">1.012</td>
<td align="RIGHT">2.215</td>
<td align="RIGHT">0.395</td>
<td align="RIGHT">1.202</td>
</tr>
<tr>
<td align="RIGHT">5.62</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">1.005</td>
<td align="RIGHT">0.742</td>
<td align="RIGHT">0.263</td>
<td align="RIGHT">2.142</td>
<td align="RIGHT">0.990</td>
<td align="RIGHT">2.207</td>
<td align="RIGHT">0.405</td>
<td align="RIGHT">1.201</td>
</tr>
<tr>
<td align="RIGHT">6.31</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">0.977</td>
<td align="RIGHT">0.724</td>
<td align="RIGHT">0.252</td>
<td align="RIGHT">2.119</td>
<td align="RIGHT">0.953</td>
<td align="RIGHT">2.154</td>
<td align="RIGHT">0.416</td>
<td align="RIGHT">1.195</td>
</tr>
<tr>
<td align="RIGHT">7.08</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">0.973</td>
<td align="RIGHT">0.722</td>
<td align="RIGHT">0.250</td>
<td align="RIGHT">2.138</td>
<td align="RIGHT">0.955</td>
<td align="RIGHT">2.163</td>
<td align="RIGHT">0.417</td>
<td align="RIGHT">1.195</td>
</tr>
<tr>
<td align="RIGHT">7.94</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">0.974</td>
<td align="RIGHT">0.722</td>
<td align="RIGHT">0.251</td>
<td align="RIGHT">2.153</td>
<td align="RIGHT">0.956</td>
<td align="RIGHT">2.161</td>
<td align="RIGHT">0.420</td>
<td align="RIGHT">1.194</td>
</tr>
<tr>
<td align="RIGHT">8.91</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">0.973</td>
<td align="RIGHT">0.723</td>
<td align="RIGHT">0.250</td>
<td align="RIGHT">2.171</td>
<td align="RIGHT">0.947</td>
<td align="RIGHT">2.181</td>
<td align="RIGHT">0.416</td>
<td align="RIGHT">1.192</td>
</tr>
<tr>
<td align="RIGHT">10.00</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">0.963</td>
<td align="RIGHT">0.715</td>
<td align="RIGHT">0.247</td>
<td align="RIGHT">2.158</td>
<td align="RIGHT">0.927</td>
<td align="RIGHT">2.138</td>
<td align="RIGHT">0.426</td>
<td align="RIGHT">1.190</td>
</tr>
<tr>
<td align="RIGHT">11.22</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">0.967</td>
<td align="RIGHT">0.718</td>
<td align="RIGHT">0.248</td>
<td align="RIGHT">2.192</td>
<td align="RIGHT">0.933</td>
<td align="RIGHT">2.178</td>
<td align="RIGHT">0.427</td>
<td align="RIGHT">1.190</td>
</tr>
<tr>
<td align="RIGHT">12.59</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">0.961</td>
<td align="RIGHT">0.714</td>
<td align="RIGHT">0.247</td>
<td align="RIGHT">2.172</td>
<td align="RIGHT">0.896</td>
<td align="RIGHT">2.151</td>
<td align="RIGHT">0.439</td>
<td align="RIGHT">1.188</td>
</tr>
<tr>
<td align="RIGHT">14.13</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">0.963</td>
<td align="RIGHT">0.715</td>
<td align="RIGHT">0.247</td>
<td align="RIGHT">2.203</td>
<td align="RIGHT">0.902</td>
<td align="RIGHT">2.168</td>
<td align="RIGHT">0.435</td>
<td align="RIGHT">1.188</td>
</tr>
<tr>
<td align="RIGHT"><strong>Age (Gyr)</strong></td>
<td align="RIGHT"><strong>[Z/Z<sub>☉</sub>]</strong></td>
<td align="RIGHT"><strong>(J-K)</strong></td>
<td align="RIGHT"><strong>(J-H)</strong></td>
<td align="RIGHT"><strong>(H-K)</strong></td>
<td align="RIGHT"><strong>Na I (Å)</strong></td>
<td align="RIGHT"><strong>Fe I (Å)</strong></td>
<td align="RIGHT"><strong>Ca I (Å)</strong></td>
<td align="RIGHT"><strong>Mg I (Å)</strong></td>
<td align="RIGHT"><strong>D<sub>CO</sub> (mag)</strong></td>
</tr>
<tr>
<td align="RIGHT">1.00</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">1.181</td>
<td align="RIGHT">0.812</td>
<td align="RIGHT">0.368</td>
<td align="RIGHT">2.191</td>
<td align="RIGHT">1.320</td>
<td align="RIGHT">2.117</td>
<td align="RIGHT">0.016</td>
<td align="RIGHT">1.176</td>
</tr>
<tr>
<td align="RIGHT">1.12</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">1.157</td>
<td align="RIGHT">0.810</td>
<td align="RIGHT">0.347</td>
<td align="RIGHT">2.205</td>
<td align="RIGHT">1.388</td>
<td align="RIGHT">2.097</td>
<td align="RIGHT">0.022</td>
<td align="RIGHT">1.176</td>
</tr>
<tr>
<td align="RIGHT">1.25</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">1.124</td>
<td align="RIGHT">0.789</td>
<td align="RIGHT">0.335</td>
<td align="RIGHT">2.149</td>
<td align="RIGHT">1.315</td>
<td align="RIGHT">2.050</td>
<td align="RIGHT">0.059</td>
<td align="RIGHT">1.175</td>
</tr>
<tr>
<td align="RIGHT">1.41</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">1.116</td>
<td align="RIGHT">0.790</td>
<td align="RIGHT">0.326</td>
<td align="RIGHT">2.144</td>
<td align="RIGHT">1.307</td>
<td align="RIGHT">2.062</td>
<td align="RIGHT">0.075</td>
<td align="RIGHT">1.177</td>
</tr>
<tr>
<td align="RIGHT">1.58</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">1.181</td>
<td align="RIGHT">0.850</td>
<td align="RIGHT">0.330</td>
<td align="RIGHT">2.269</td>
<td align="RIGHT">1.130</td>
<td align="RIGHT">2.486</td>
<td align="RIGHT">0.343</td>
<td align="RIGHT">1.229</td>
</tr>
<tr>
<td align="RIGHT">1.77</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">1.031</td>
<td align="RIGHT">0.759</td>
<td align="RIGHT">0.271</td>
<td align="RIGHT">2.172</td>
<td align="RIGHT">1.076</td>
<td align="RIGHT">2.297</td>
<td align="RIGHT">0.340</td>
<td align="RIGHT">1.211</td>
</tr>
<tr>
<td align="RIGHT">1.99</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">1.018</td>
<td align="RIGHT">0.752</td>
<td align="RIGHT">0.266</td>
<td align="RIGHT">2.198</td>
<td align="RIGHT">1.091</td>
<td align="RIGHT">2.290</td>
<td align="RIGHT">0.339</td>
<td align="RIGHT">1.210</td>
</tr>
<tr>
<td align="RIGHT">2.23</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">1.003</td>
<td align="RIGHT">0.744</td>
<td align="RIGHT">0.259</td>
<td align="RIGHT">2.152</td>
<td align="RIGHT">1.048</td>
<td align="RIGHT">2.226</td>
<td align="RIGHT">0.363</td>
<td align="RIGHT">1.206</td>
</tr>
<tr>
<td align="RIGHT">2.51</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.990</td>
<td align="RIGHT">0.736</td>
<td align="RIGHT">0.253</td>
<td align="RIGHT">2.095</td>
<td align="RIGHT">1.003</td>
<td align="RIGHT">2.167</td>
<td align="RIGHT">0.383</td>
<td align="RIGHT">1.203</td>
</tr>
<tr>
<td align="RIGHT">2.81</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.993</td>
<td align="RIGHT">0.740</td>
<td align="RIGHT">0.252</td>
<td align="RIGHT">2.090</td>
<td align="RIGHT">0.986</td>
<td align="RIGHT">2.199</td>
<td align="RIGHT">0.386</td>
<td align="RIGHT">1.200</td>
</tr>
<tr>
<td align="RIGHT">3.16</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.986</td>
<td align="RIGHT">0.735</td>
<td align="RIGHT">0.251</td>
<td align="RIGHT">2.112</td>
<td align="RIGHT">0.999</td>
<td align="RIGHT">2.149</td>
<td align="RIGHT">0.394</td>
<td align="RIGHT">1.201</td>
</tr>
<tr>
<td align="RIGHT">3.54</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.978</td>
<td align="RIGHT">0.734</td>
<td align="RIGHT">0.243</td>
<td align="RIGHT">2.153</td>
<td align="RIGHT">1.025</td>
<td align="RIGHT">2.176</td>
<td align="RIGHT">0.386</td>
<td align="RIGHT">1.201</td>
</tr>
<tr>
<td align="RIGHT">3.98</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.974</td>
<td align="RIGHT">0.731</td>
<td align="RIGHT">0.243</td>
<td align="RIGHT">2.113</td>
<td align="RIGHT">0.979</td>
<td align="RIGHT">2.150</td>
<td align="RIGHT">0.405</td>
<td align="RIGHT">1.198</td>
</tr>
<tr>
<td align="RIGHT">4.46</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.969</td>
<td align="RIGHT">0.728</td>
<td align="RIGHT">0.240</td>
<td align="RIGHT">2.108</td>
<td align="RIGHT">0.964</td>
<td align="RIGHT">2.151</td>
<td align="RIGHT">0.409</td>
<td align="RIGHT">1.196</td>
</tr>
<tr>
<td align="RIGHT">5.01</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.959</td>
<td align="RIGHT">0.720</td>
<td align="RIGHT">0.239</td>
<td align="RIGHT">2.084</td>
<td align="RIGHT">0.930</td>
<td align="RIGHT">2.117</td>
<td align="RIGHT">0.421</td>
<td align="RIGHT">1.192</td>
</tr>
<tr>
<td align="RIGHT">5.62</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.960</td>
<td align="RIGHT">0.721</td>
<td align="RIGHT">0.239</td>
<td align="RIGHT">2.085</td>
<td align="RIGHT">0.913</td>
<td align="RIGHT">2.128</td>
<td align="RIGHT">0.430</td>
<td align="RIGHT">1.191</td>
</tr>
<tr>
<td align="RIGHT">6.31</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.958</td>
<td align="RIGHT">0.721</td>
<td align="RIGHT">0.236</td>
<td align="RIGHT">2.129</td>
<td align="RIGHT">0.927</td>
<td align="RIGHT">2.173</td>
<td align="RIGHT">0.423</td>
<td align="RIGHT">1.191</td>
</tr>
<tr>
<td align="RIGHT">7.08</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.954</td>
<td align="RIGHT">0.717</td>
<td align="RIGHT">0.237</td>
<td align="RIGHT">2.118</td>
<td align="RIGHT">0.891</td>
<td align="RIGHT">2.143</td>
<td align="RIGHT">0.443</td>
<td align="RIGHT">1.188</td>
</tr>
<tr>
<td align="RIGHT">7.94</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.953</td>
<td align="RIGHT">0.718</td>
<td align="RIGHT">0.235</td>
<td align="RIGHT">2.248</td>
<td align="RIGHT">0.975</td>
<td align="RIGHT">2.206</td>
<td align="RIGHT">0.415</td>
<td align="RIGHT">1.192</td>
</tr>
<tr>
<td align="RIGHT">8.91</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.943</td>
<td align="RIGHT">0.712</td>
<td align="RIGHT">0.231</td>
<td align="RIGHT">2.224</td>
<td align="RIGHT">0.929</td>
<td align="RIGHT">2.184</td>
<td align="RIGHT">0.439</td>
<td align="RIGHT">1.188</td>
</tr>
<tr>
<td align="RIGHT">10.00</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.940</td>
<td align="RIGHT">0.708</td>
<td align="RIGHT">0.232</td>
<td align="RIGHT">2.174</td>
<td align="RIGHT">0.866</td>
<td align="RIGHT">2.144</td>
<td align="RIGHT">0.463</td>
<td align="RIGHT">1.184</td>
</tr>
<tr>
<td align="RIGHT">11.22</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.938</td>
<td align="RIGHT">0.708</td>
<td align="RIGHT">0.229</td>
<td align="RIGHT">2.190</td>
<td align="RIGHT">0.855</td>
<td align="RIGHT">2.161</td>
<td align="RIGHT">0.470</td>
<td align="RIGHT">1.182</td>
</tr>
<tr>
<td align="RIGHT">12.59</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.942</td>
<td align="RIGHT">0.710</td>
<td align="RIGHT">0.231</td>
<td align="RIGHT">2.190</td>
<td align="RIGHT">0.837</td>
<td align="RIGHT">2.160</td>
<td align="RIGHT">0.477</td>
<td align="RIGHT">1.181</td>
</tr>
<tr>
<td align="RIGHT">14.13</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.944</td>
<td align="RIGHT">0.713</td>
<td align="RIGHT">0.230</td>
<td align="RIGHT">2.244</td>
<td align="RIGHT">0.852</td>
<td align="RIGHT">2.236</td>
<td align="RIGHT">0.462</td>
<td align="RIGHT">1.181</td>
</tr>
</tbody>
</table>