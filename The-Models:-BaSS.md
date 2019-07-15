<strong>Spectral Energy Distributions of our BaSS models</strong>

The spectral energy distributions (SEDs) can be downloaded in a zip-file from this <a title="BaSS models" href="https://github.com/Astro-SMG/SSP_models_in_the_NIR/blob/master/BaSS.zip">link</a> in ascii format.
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

<strong>Integrated colours and line-strength indices from our BaSS models</strong>

These are the integrated colours and the line strength indices from the Spectral Energy Distributions of the our Single Stellar Population. The SEDs were convolved to a velocity dispersion of 350 km s<sup>-1</sup> before calculating indices.

<a name="590"></a>
<table border="1" cellpadding="3"><caption><strong>Table B.3:</strong> Integrated colours and abundances for the BaSS models as a function of age and metallicity</caption>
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
<td align="RIGHT">0.867</td>
<td align="RIGHT">0.659</td>
<td align="RIGHT">0.208</td>
<td align="RIGHT">1.891</td>
<td align="RIGHT">1.067</td>
<td align="RIGHT">1.907</td>
<td align="RIGHT">0.216</td>
<td align="RIGHT">1.186</td>
</tr>
<tr>
<td align="RIGHT">1.25</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.849</td>
<td align="RIGHT">0.649</td>
<td align="RIGHT">0.199</td>
<td align="RIGHT">1.841</td>
<td align="RIGHT">1.023</td>
<td align="RIGHT">1.874</td>
<td align="RIGHT">0.233</td>
<td align="RIGHT">1.184</td>
</tr>
<tr>
<td align="RIGHT">1.50</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.842</td>
<td align="RIGHT">0.646</td>
<td align="RIGHT">0.196</td>
<td align="RIGHT">1.825</td>
<td align="RIGHT">1.004</td>
<td align="RIGHT">1.861</td>
<td align="RIGHT">0.243</td>
<td align="RIGHT">1.183</td>
</tr>
<tr>
<td align="RIGHT">1.75</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.824</td>
<td align="RIGHT">0.640</td>
<td align="RIGHT">0.183</td>
<td align="RIGHT">1.834</td>
<td align="RIGHT">0.957</td>
<td align="RIGHT">1.899</td>
<td align="RIGHT">0.287</td>
<td align="RIGHT">1.191</td>
</tr>
<tr>
<td align="RIGHT">2.00</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.821</td>
<td align="RIGHT">0.637</td>
<td align="RIGHT">0.183</td>
<td align="RIGHT">1.825</td>
<td align="RIGHT">0.948</td>
<td align="RIGHT">1.882</td>
<td align="RIGHT">0.293</td>
<td align="RIGHT">1.190</td>
</tr>
<tr>
<td align="RIGHT">2.25</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.819</td>
<td align="RIGHT">0.636</td>
<td align="RIGHT">0.183</td>
<td align="RIGHT">1.812</td>
<td align="RIGHT">0.938</td>
<td align="RIGHT">1.869</td>
<td align="RIGHT">0.297</td>
<td align="RIGHT">1.190</td>
</tr>
<tr>
<td align="RIGHT">2.50</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.814</td>
<td align="RIGHT">0.632</td>
<td align="RIGHT">0.181</td>
<td align="RIGHT">1.798</td>
<td align="RIGHT">0.927</td>
<td align="RIGHT">1.857</td>
<td align="RIGHT">0.299</td>
<td align="RIGHT">1.188</td>
</tr>
<tr>
<td align="RIGHT">2.75</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.813</td>
<td align="RIGHT">0.631</td>
<td align="RIGHT">0.181</td>
<td align="RIGHT">1.799</td>
<td align="RIGHT">0.927</td>
<td align="RIGHT">1.855</td>
<td align="RIGHT">0.300</td>
<td align="RIGHT">1.189</td>
</tr>
<tr>
<td align="RIGHT">3.00</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.810</td>
<td align="RIGHT">0.629</td>
<td align="RIGHT">0.180</td>
<td align="RIGHT">1.797</td>
<td align="RIGHT">0.925</td>
<td align="RIGHT">1.855</td>
<td align="RIGHT">0.300</td>
<td align="RIGHT">1.188</td>
</tr>
<tr>
<td align="RIGHT">3.25</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.807</td>
<td align="RIGHT">0.628</td>
<td align="RIGHT">0.178</td>
<td align="RIGHT">1.789</td>
<td align="RIGHT">0.920</td>
<td align="RIGHT">1.853</td>
<td align="RIGHT">0.300</td>
<td align="RIGHT">1.188</td>
</tr>
<tr>
<td align="RIGHT">3.50</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.807</td>
<td align="RIGHT">0.628</td>
<td align="RIGHT">0.178</td>
<td align="RIGHT">1.792</td>
<td align="RIGHT">0.922</td>
<td align="RIGHT">1.856</td>
<td align="RIGHT">0.302</td>
<td align="RIGHT">1.188</td>
</tr>
<tr>
<td align="RIGHT">3.75</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.808</td>
<td align="RIGHT">0.629</td>
<td align="RIGHT">0.179</td>
<td align="RIGHT">1.792</td>
<td align="RIGHT">0.921</td>
<td align="RIGHT">1.857</td>
<td align="RIGHT">0.303</td>
<td align="RIGHT">1.188</td>
</tr>
<tr>
<td align="RIGHT">4.00</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.806</td>
<td align="RIGHT">0.627</td>
<td align="RIGHT">0.178</td>
<td align="RIGHT">1.788</td>
<td align="RIGHT">0.917</td>
<td align="RIGHT">1.852</td>
<td align="RIGHT">0.305</td>
<td align="RIGHT">1.188</td>
</tr>
<tr>
<td align="RIGHT">4.50</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.810</td>
<td align="RIGHT">0.630</td>
<td align="RIGHT">0.180</td>
<td align="RIGHT">1.790</td>
<td align="RIGHT">0.919</td>
<td align="RIGHT">1.856</td>
<td align="RIGHT">0.308</td>
<td align="RIGHT">1.189</td>
</tr>
<tr>
<td align="RIGHT">5.00</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.812</td>
<td align="RIGHT">0.631</td>
<td align="RIGHT">0.181</td>
<td align="RIGHT">1.794</td>
<td align="RIGHT">0.921</td>
<td align="RIGHT">1.858</td>
<td align="RIGHT">0.309</td>
<td align="RIGHT">1.189</td>
</tr>
<tr>
<td align="RIGHT">5.50</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.809</td>
<td align="RIGHT">0.628</td>
<td align="RIGHT">0.181</td>
<td align="RIGHT">1.787</td>
<td align="RIGHT">0.914</td>
<td align="RIGHT">1.847</td>
<td align="RIGHT">0.311</td>
<td align="RIGHT">1.188</td>
</tr>
<tr>
<td align="RIGHT">6.00</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.813</td>
<td align="RIGHT">0.631</td>
<td align="RIGHT">0.182</td>
<td align="RIGHT">1.795</td>
<td align="RIGHT">0.918</td>
<td align="RIGHT">1.855</td>
<td align="RIGHT">0.312</td>
<td align="RIGHT">1.188</td>
</tr>
<tr>
<td align="RIGHT">6.50</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.816</td>
<td align="RIGHT">0.632</td>
<td align="RIGHT">0.183</td>
<td align="RIGHT">1.800</td>
<td align="RIGHT">0.920</td>
<td align="RIGHT">1.859</td>
<td align="RIGHT">0.313</td>
<td align="RIGHT">1.189</td>
</tr>
<tr>
<td align="RIGHT">7.00</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.820</td>
<td align="RIGHT">0.635</td>
<td align="RIGHT">0.185</td>
<td align="RIGHT">1.806</td>
<td align="RIGHT">0.922</td>
<td align="RIGHT">1.863</td>
<td align="RIGHT">0.315</td>
<td align="RIGHT">1.189</td>
</tr>
<tr>
<td align="RIGHT">7.50</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.822</td>
<td align="RIGHT">0.635</td>
<td align="RIGHT">0.186</td>
<td align="RIGHT">1.807</td>
<td align="RIGHT">0.921</td>
<td align="RIGHT">1.863</td>
<td align="RIGHT">0.317</td>
<td align="RIGHT">1.189</td>
</tr>
<tr>
<td align="RIGHT">8.00</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.824</td>
<td align="RIGHT">0.637</td>
<td align="RIGHT">0.187</td>
<td align="RIGHT">1.811</td>
<td align="RIGHT">0.922</td>
<td align="RIGHT">1.866</td>
<td align="RIGHT">0.317</td>
<td align="RIGHT">1.189</td>
</tr>
<tr>
<td align="RIGHT">8.50</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.828</td>
<td align="RIGHT">0.639</td>
<td align="RIGHT">0.189</td>
<td align="RIGHT">1.818</td>
<td align="RIGHT">0.926</td>
<td align="RIGHT">1.871</td>
<td align="RIGHT">0.317</td>
<td align="RIGHT">1.189</td>
</tr>
<tr>
<td align="RIGHT">9.00</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.831</td>
<td align="RIGHT">0.641</td>
<td align="RIGHT">0.190</td>
<td align="RIGHT">1.825</td>
<td align="RIGHT">0.929</td>
<td align="RIGHT">1.877</td>
<td align="RIGHT">0.316</td>
<td align="RIGHT">1.189</td>
</tr>
<tr>
<td align="RIGHT">9.50</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.834</td>
<td align="RIGHT">0.642</td>
<td align="RIGHT">0.192</td>
<td align="RIGHT">1.831</td>
<td align="RIGHT">0.931</td>
<td align="RIGHT">1.880</td>
<td align="RIGHT">0.318</td>
<td align="RIGHT">1.190</td>
</tr>
<tr>
<td align="RIGHT">10.00</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.836</td>
<td align="RIGHT">0.642</td>
<td align="RIGHT">0.193</td>
<td align="RIGHT">1.836</td>
<td align="RIGHT">0.933</td>
<td align="RIGHT">1.883</td>
<td align="RIGHT">0.319</td>
<td align="RIGHT">1.190</td>
</tr>
<tr>
<td align="RIGHT">11.00</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.840</td>
<td align="RIGHT">0.645</td>
<td align="RIGHT">0.195</td>
<td align="RIGHT">1.849</td>
<td align="RIGHT">0.940</td>
<td align="RIGHT">1.894</td>
<td align="RIGHT">0.319</td>
<td align="RIGHT">1.191</td>
</tr>
<tr>
<td align="RIGHT">12.00</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.840</td>
<td align="RIGHT">0.644</td>
<td align="RIGHT">0.196</td>
<td align="RIGHT">1.857</td>
<td align="RIGHT">0.942</td>
<td align="RIGHT">1.898</td>
<td align="RIGHT">0.319</td>
<td align="RIGHT">1.191</td>
</tr>
<tr>
<td align="RIGHT">13.00</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.839</td>
<td align="RIGHT">0.642</td>
<td align="RIGHT">0.197</td>
<td align="RIGHT">1.861</td>
<td align="RIGHT">0.943</td>
<td align="RIGHT">1.898</td>
<td align="RIGHT">0.319</td>
<td align="RIGHT">1.191</td>
</tr>
<tr>
<td align="RIGHT">14.00</td>
<td align="RIGHT">−0.70</td>
<td align="RIGHT">0.838</td>
<td align="RIGHT">0.641</td>
<td align="RIGHT">0.197</td>
<td align="RIGHT">1.871</td>
<td align="RIGHT">0.949</td>
<td align="RIGHT">1.904</td>
<td align="RIGHT">0.317</td>
<td align="RIGHT">1.192</td>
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
<td align="RIGHT">0.920</td>
<td align="RIGHT">0.691</td>
<td align="RIGHT">0.228</td>
<td align="RIGHT">1.942</td>
<td align="RIGHT">1.172</td>
<td align="RIGHT">1.941</td>
<td align="RIGHT">0.158</td>
<td align="RIGHT">1.181</td>
</tr>
<tr>
<td align="RIGHT">1.25</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.898</td>
<td align="RIGHT">0.682</td>
<td align="RIGHT">0.215</td>
<td align="RIGHT">1.912</td>
<td align="RIGHT">1.130</td>
<td align="RIGHT">1.938</td>
<td align="RIGHT">0.188</td>
<td align="RIGHT">1.183</td>
</tr>
<tr>
<td align="RIGHT">1.50</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.883</td>
<td align="RIGHT">0.676</td>
<td align="RIGHT">0.206</td>
<td align="RIGHT">1.883</td>
<td align="RIGHT">1.094</td>
<td align="RIGHT">1.927</td>
<td align="RIGHT">0.212</td>
<td align="RIGHT">1.183</td>
</tr>
<tr>
<td align="RIGHT">1.75</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.860</td>
<td align="RIGHT">0.669</td>
<td align="RIGHT">0.191</td>
<td align="RIGHT">1.882</td>
<td align="RIGHT">0.992</td>
<td align="RIGHT">2.005</td>
<td align="RIGHT">0.294</td>
<td align="RIGHT">1.194</td>
</tr>
<tr>
<td align="RIGHT">2.00</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.857</td>
<td align="RIGHT">0.667</td>
<td align="RIGHT">0.189</td>
<td align="RIGHT">1.874</td>
<td align="RIGHT">0.986</td>
<td align="RIGHT">1.997</td>
<td align="RIGHT">0.298</td>
<td align="RIGHT">1.193</td>
</tr>
<tr>
<td align="RIGHT">2.25</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.856</td>
<td align="RIGHT">0.667</td>
<td align="RIGHT">0.189</td>
<td align="RIGHT">1.876</td>
<td align="RIGHT">0.986</td>
<td align="RIGHT">1.997</td>
<td align="RIGHT">0.298</td>
<td align="RIGHT">1.193</td>
</tr>
<tr>
<td align="RIGHT">2.50</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.856</td>
<td align="RIGHT">0.667</td>
<td align="RIGHT">0.189</td>
<td align="RIGHT">1.873</td>
<td align="RIGHT">0.983</td>
<td align="RIGHT">1.994</td>
<td align="RIGHT">0.299</td>
<td align="RIGHT">1.193</td>
</tr>
<tr>
<td align="RIGHT">2.75</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.856</td>
<td align="RIGHT">0.666</td>
<td align="RIGHT">0.189</td>
<td align="RIGHT">1.872</td>
<td align="RIGHT">0.980</td>
<td align="RIGHT">1.993</td>
<td align="RIGHT">0.299</td>
<td align="RIGHT">1.193</td>
</tr>
<tr>
<td align="RIGHT">3.00</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.855</td>
<td align="RIGHT">0.666</td>
<td align="RIGHT">0.189</td>
<td align="RIGHT">1.871</td>
<td align="RIGHT">0.979</td>
<td align="RIGHT">1.991</td>
<td align="RIGHT">0.300</td>
<td align="RIGHT">1.192</td>
</tr>
<tr>
<td align="RIGHT">3.25</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.857</td>
<td align="RIGHT">0.667</td>
<td align="RIGHT">0.189</td>
<td align="RIGHT">1.878</td>
<td align="RIGHT">0.982</td>
<td align="RIGHT">1.998</td>
<td align="RIGHT">0.300</td>
<td align="RIGHT">1.193</td>
</tr>
<tr>
<td align="RIGHT">3.50</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.859</td>
<td align="RIGHT">0.668</td>
<td align="RIGHT">0.190</td>
<td align="RIGHT">1.887</td>
<td align="RIGHT">0.988</td>
<td align="RIGHT">2.004</td>
<td align="RIGHT">0.299</td>
<td align="RIGHT">1.193</td>
</tr>
<tr>
<td align="RIGHT">3.75</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.858</td>
<td align="RIGHT">0.667</td>
<td align="RIGHT">0.190</td>
<td align="RIGHT">1.884</td>
<td align="RIGHT">0.984</td>
<td align="RIGHT">2.000</td>
<td align="RIGHT">0.301</td>
<td align="RIGHT">1.193</td>
</tr>
<tr>
<td align="RIGHT">4.00</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.860</td>
<td align="RIGHT">0.669</td>
<td align="RIGHT">0.191</td>
<td align="RIGHT">1.891</td>
<td align="RIGHT">0.988</td>
<td align="RIGHT">2.007</td>
<td align="RIGHT">0.300</td>
<td align="RIGHT">1.193</td>
</tr>
<tr>
<td align="RIGHT">4.50</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.863</td>
<td align="RIGHT">0.671</td>
<td align="RIGHT">0.192</td>
<td align="RIGHT">1.899</td>
<td align="RIGHT">0.990</td>
<td align="RIGHT">2.015</td>
<td align="RIGHT">0.301</td>
<td align="RIGHT">1.193</td>
</tr>
<tr>
<td align="RIGHT">5.00</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.864</td>
<td align="RIGHT">0.671</td>
<td align="RIGHT">0.193</td>
<td align="RIGHT">1.905</td>
<td align="RIGHT">0.991</td>
<td align="RIGHT">2.020</td>
<td align="RIGHT">0.301</td>
<td align="RIGHT">1.193</td>
</tr>
<tr>
<td align="RIGHT">5.50</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.868</td>
<td align="RIGHT">0.674</td>
<td align="RIGHT">0.194</td>
<td align="RIGHT">1.916</td>
<td align="RIGHT">0.998</td>
<td align="RIGHT">2.029</td>
<td align="RIGHT">0.301</td>
<td align="RIGHT">1.193</td>
</tr>
<tr>
<td align="RIGHT">6.00</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.872</td>
<td align="RIGHT">0.676</td>
<td align="RIGHT">0.195</td>
<td align="RIGHT">1.925</td>
<td align="RIGHT">1.001</td>
<td align="RIGHT">2.037</td>
<td align="RIGHT">0.302</td>
<td align="RIGHT">1.194</td>
</tr>
<tr>
<td align="RIGHT">6.50</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.873</td>
<td align="RIGHT">0.677</td>
<td align="RIGHT">0.196</td>
<td align="RIGHT">1.928</td>
<td align="RIGHT">1.000</td>
<td align="RIGHT">2.040</td>
<td align="RIGHT">0.303</td>
<td align="RIGHT">1.193</td>
</tr>
<tr>
<td align="RIGHT">7.00</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.875</td>
<td align="RIGHT">0.677</td>
<td align="RIGHT">0.197</td>
<td align="RIGHT">1.934</td>
<td align="RIGHT">1.002</td>
<td align="RIGHT">2.047</td>
<td align="RIGHT">0.304</td>
<td align="RIGHT">1.194</td>
</tr>
<tr>
<td align="RIGHT">7.50</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.877</td>
<td align="RIGHT">0.679</td>
<td align="RIGHT">0.198</td>
<td align="RIGHT">1.940</td>
<td align="RIGHT">1.005</td>
<td align="RIGHT">2.053</td>
<td align="RIGHT">0.303</td>
<td align="RIGHT">1.194</td>
</tr>
<tr>
<td align="RIGHT">8.00</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.881</td>
<td align="RIGHT">0.682</td>
<td align="RIGHT">0.199</td>
<td align="RIGHT">1.948</td>
<td align="RIGHT">1.008</td>
<td align="RIGHT">2.060</td>
<td align="RIGHT">0.303</td>
<td align="RIGHT">1.194</td>
</tr>
<tr>
<td align="RIGHT">8.50</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.885</td>
<td align="RIGHT">0.684</td>
<td align="RIGHT">0.200</td>
<td align="RIGHT">1.956</td>
<td align="RIGHT">1.011</td>
<td align="RIGHT">2.069</td>
<td align="RIGHT">0.303</td>
<td align="RIGHT">1.194</td>
</tr>
<tr>
<td align="RIGHT">9.00</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.887</td>
<td align="RIGHT">0.685</td>
<td align="RIGHT">0.202</td>
<td align="RIGHT">1.964</td>
<td align="RIGHT">1.014</td>
<td align="RIGHT">2.076</td>
<td align="RIGHT">0.303</td>
<td align="RIGHT">1.194</td>
</tr>
<tr>
<td align="RIGHT">9.50</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.889</td>
<td align="RIGHT">0.686</td>
<td align="RIGHT">0.203</td>
<td align="RIGHT">1.969</td>
<td align="RIGHT">1.015</td>
<td align="RIGHT">2.081</td>
<td align="RIGHT">0.303</td>
<td align="RIGHT">1.194</td>
</tr>
<tr>
<td align="RIGHT">10.00</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.892</td>
<td align="RIGHT">0.687</td>
<td align="RIGHT">0.204</td>
<td align="RIGHT">1.976</td>
<td align="RIGHT">1.017</td>
<td align="RIGHT">2.088</td>
<td align="RIGHT">0.303</td>
<td align="RIGHT">1.195</td>
</tr>
<tr>
<td align="RIGHT">11.00</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.895</td>
<td align="RIGHT">0.689</td>
<td align="RIGHT">0.206</td>
<td align="RIGHT">1.994</td>
<td align="RIGHT">1.026</td>
<td align="RIGHT">2.102</td>
<td align="RIGHT">0.301</td>
<td align="RIGHT">1.195</td>
</tr>
<tr>
<td align="RIGHT">12.00</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.894</td>
<td align="RIGHT">0.688</td>
<td align="RIGHT">0.205</td>
<td align="RIGHT">1.993</td>
<td align="RIGHT">1.020</td>
<td align="RIGHT">2.102</td>
<td align="RIGHT">0.306</td>
<td align="RIGHT">1.195</td>
</tr>
<tr>
<td align="RIGHT">13.00</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.895</td>
<td align="RIGHT">0.689</td>
<td align="RIGHT">0.206</td>
<td align="RIGHT">2.009</td>
<td align="RIGHT">1.030</td>
<td align="RIGHT">2.116</td>
<td align="RIGHT">0.303</td>
<td align="RIGHT">1.195</td>
</tr>
<tr>
<td align="RIGHT">14.00</td>
<td align="RIGHT">−0.40</td>
<td align="RIGHT">0.897</td>
<td align="RIGHT">0.690</td>
<td align="RIGHT">0.207</td>
<td align="RIGHT">2.015</td>
<td align="RIGHT">1.030</td>
<td align="RIGHT">2.124</td>
<td align="RIGHT">0.305</td>
<td align="RIGHT">1.195</td>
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
<td align="RIGHT">0.994</td>
<td align="RIGHT">0.724</td>
<td align="RIGHT">0.269</td>
<td align="RIGHT">2.016</td>
<td align="RIGHT">1.166</td>
<td align="RIGHT">2.020</td>
<td align="RIGHT">0.178</td>
<td align="RIGHT">1.184</td>
</tr>
<tr>
<td align="RIGHT">1.25</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">0.961</td>
<td align="RIGHT">0.708</td>
<td align="RIGHT">0.252</td>
<td align="RIGHT">1.984</td>
<td align="RIGHT">1.103</td>
<td align="RIGHT">2.039</td>
<td align="RIGHT">0.222</td>
<td align="RIGHT">1.186</td>
</tr>
<tr>
<td align="RIGHT">1.50</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">0.939</td>
<td align="RIGHT">0.701</td>
<td align="RIGHT">0.238</td>
<td align="RIGHT">1.942</td>
<td align="RIGHT">1.083</td>
<td align="RIGHT">1.984</td>
<td align="RIGHT">0.264</td>
<td align="RIGHT">1.186</td>
</tr>
<tr>
<td align="RIGHT">1.75</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">0.920</td>
<td align="RIGHT">0.695</td>
<td align="RIGHT">0.224</td>
<td align="RIGHT">1.923</td>
<td align="RIGHT">0.984</td>
<td align="RIGHT">2.029</td>
<td align="RIGHT">0.375</td>
<td align="RIGHT">1.198</td>
</tr>
<tr>
<td align="RIGHT">2.00</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">0.920</td>
<td align="RIGHT">0.695</td>
<td align="RIGHT">0.224</td>
<td align="RIGHT">1.913</td>
<td align="RIGHT">0.971</td>
<td align="RIGHT">2.020</td>
<td align="RIGHT">0.383</td>
<td align="RIGHT">1.197</td>
</tr>
<tr>
<td align="RIGHT">2.25</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">0.921</td>
<td align="RIGHT">0.696</td>
<td align="RIGHT">0.225</td>
<td align="RIGHT">1.910</td>
<td align="RIGHT">0.965</td>
<td align="RIGHT">2.019</td>
<td align="RIGHT">0.387</td>
<td align="RIGHT">1.197</td>
</tr>
<tr>
<td align="RIGHT">2.50</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">0.925</td>
<td align="RIGHT">0.697</td>
<td align="RIGHT">0.227</td>
<td align="RIGHT">1.915</td>
<td align="RIGHT">0.966</td>
<td align="RIGHT">2.016</td>
<td align="RIGHT">0.392</td>
<td align="RIGHT">1.196</td>
</tr>
<tr>
<td align="RIGHT">2.75</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">0.927</td>
<td align="RIGHT">0.699</td>
<td align="RIGHT">0.228</td>
<td align="RIGHT">1.919</td>
<td align="RIGHT">0.965</td>
<td align="RIGHT">2.026</td>
<td align="RIGHT">0.394</td>
<td align="RIGHT">1.196</td>
</tr>
<tr>
<td align="RIGHT">3.00</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">0.928</td>
<td align="RIGHT">0.699</td>
<td align="RIGHT">0.228</td>
<td align="RIGHT">1.918</td>
<td align="RIGHT">0.964</td>
<td align="RIGHT">2.021</td>
<td align="RIGHT">0.398</td>
<td align="RIGHT">1.196</td>
</tr>
<tr>
<td align="RIGHT">3.25</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">0.932</td>
<td align="RIGHT">0.703</td>
<td align="RIGHT">0.229</td>
<td align="RIGHT">1.945</td>
<td align="RIGHT">0.984</td>
<td align="RIGHT">2.054</td>
<td align="RIGHT">0.390</td>
<td align="RIGHT">1.197</td>
</tr>
<tr>
<td align="RIGHT">3.50</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">0.933</td>
<td align="RIGHT">0.704</td>
<td align="RIGHT">0.229</td>
<td align="RIGHT">1.956</td>
<td align="RIGHT">0.990</td>
<td align="RIGHT">2.066</td>
<td align="RIGHT">0.390</td>
<td align="RIGHT">1.197</td>
</tr>
<tr>
<td align="RIGHT">3.75</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">0.929</td>
<td align="RIGHT">0.701</td>
<td align="RIGHT">0.228</td>
<td align="RIGHT">1.949</td>
<td align="RIGHT">0.982</td>
<td align="RIGHT">2.054</td>
<td align="RIGHT">0.396</td>
<td align="RIGHT">1.196</td>
</tr>
<tr>
<td align="RIGHT">4.00</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">0.930</td>
<td align="RIGHT">0.700</td>
<td align="RIGHT">0.230</td>
<td align="RIGHT">1.933</td>
<td align="RIGHT">0.965</td>
<td align="RIGHT">2.025</td>
<td align="RIGHT">0.408</td>
<td align="RIGHT">1.195</td>
</tr>
<tr>
<td align="RIGHT">4.50</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">0.931</td>
<td align="RIGHT">0.700</td>
<td align="RIGHT">0.230</td>
<td align="RIGHT">1.933</td>
<td align="RIGHT">0.962</td>
<td align="RIGHT">2.020</td>
<td align="RIGHT">0.415</td>
<td align="RIGHT">1.196</td>
</tr>
<tr>
<td align="RIGHT">5.00</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">0.933</td>
<td align="RIGHT">0.700</td>
<td align="RIGHT">0.233</td>
<td align="RIGHT">1.927</td>
<td align="RIGHT">0.951</td>
<td align="RIGHT">2.002</td>
<td align="RIGHT">0.425</td>
<td align="RIGHT">1.195</td>
</tr>
<tr>
<td align="RIGHT">5.50</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">0.938</td>
<td align="RIGHT">0.702</td>
<td align="RIGHT">0.236</td>
<td align="RIGHT">1.919</td>
<td align="RIGHT">0.936</td>
<td align="RIGHT">1.989</td>
<td align="RIGHT">0.436</td>
<td align="RIGHT">1.195</td>
</tr>
<tr>
<td align="RIGHT">6.00</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">0.942</td>
<td align="RIGHT">0.702</td>
<td align="RIGHT">0.240</td>
<td align="RIGHT">1.900</td>
<td align="RIGHT">0.917</td>
<td align="RIGHT">1.944</td>
<td align="RIGHT">0.454</td>
<td align="RIGHT">1.194</td>
</tr>
<tr>
<td align="RIGHT">6.50</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">0.942</td>
<td align="RIGHT">0.704</td>
<td align="RIGHT">0.237</td>
<td align="RIGHT">1.934</td>
<td align="RIGHT">0.940</td>
<td align="RIGHT">2.003</td>
<td align="RIGHT">0.439</td>
<td align="RIGHT">1.195</td>
</tr>
<tr>
<td align="RIGHT">7.00</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">0.944</td>
<td align="RIGHT">0.706</td>
<td align="RIGHT">0.238</td>
<td align="RIGHT">1.938</td>
<td align="RIGHT">0.944</td>
<td align="RIGHT">1.994</td>
<td align="RIGHT">0.442</td>
<td align="RIGHT">1.195</td>
</tr>
<tr>
<td align="RIGHT">7.50</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">0.946</td>
<td align="RIGHT">0.706</td>
<td align="RIGHT">0.239</td>
<td align="RIGHT">1.932</td>
<td align="RIGHT">0.936</td>
<td align="RIGHT">1.982</td>
<td align="RIGHT">0.448</td>
<td align="RIGHT">1.195</td>
</tr>
<tr>
<td align="RIGHT">8.00</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">0.948</td>
<td align="RIGHT">0.707</td>
<td align="RIGHT">0.241</td>
<td align="RIGHT">1.931</td>
<td align="RIGHT">0.929</td>
<td align="RIGHT">1.981</td>
<td align="RIGHT">0.452</td>
<td align="RIGHT">1.194</td>
</tr>
<tr>
<td align="RIGHT">8.50</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">0.949</td>
<td align="RIGHT">0.705</td>
<td align="RIGHT">0.243</td>
<td align="RIGHT">1.905</td>
<td align="RIGHT">0.903</td>
<td align="RIGHT">1.939</td>
<td align="RIGHT">0.470</td>
<td align="RIGHT">1.193</td>
</tr>
<tr>
<td align="RIGHT">9.00</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">0.947</td>
<td align="RIGHT">0.701</td>
<td align="RIGHT">0.245</td>
<td align="RIGHT">1.872</td>
<td align="RIGHT">0.876</td>
<td align="RIGHT">1.882</td>
<td align="RIGHT">0.488</td>
<td align="RIGHT">1.192</td>
</tr>
<tr>
<td align="RIGHT">9.50</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">0.946</td>
<td align="RIGHT">0.707</td>
<td align="RIGHT">0.238</td>
<td align="RIGHT">1.955</td>
<td align="RIGHT">0.942</td>
<td align="RIGHT">2.008</td>
<td align="RIGHT">0.448</td>
<td align="RIGHT">1.195</td>
</tr>
<tr>
<td align="RIGHT">10.00</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">0.947</td>
<td align="RIGHT">0.707</td>
<td align="RIGHT">0.239</td>
<td align="RIGHT">1.955</td>
<td align="RIGHT">0.940</td>
<td align="RIGHT">2.010</td>
<td align="RIGHT">0.450</td>
<td align="RIGHT">1.195</td>
</tr>
<tr>
<td align="RIGHT">11.00</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">0.951</td>
<td align="RIGHT">0.710</td>
<td align="RIGHT">0.241</td>
<td align="RIGHT">1.966</td>
<td align="RIGHT">0.941</td>
<td align="RIGHT">2.030</td>
<td align="RIGHT">0.450</td>
<td align="RIGHT">1.195</td>
</tr>
<tr>
<td align="RIGHT">12.00</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">0.951</td>
<td align="RIGHT">0.711</td>
<td align="RIGHT">0.240</td>
<td align="RIGHT">1.983</td>
<td align="RIGHT">0.951</td>
<td align="RIGHT">2.055</td>
<td align="RIGHT">0.446</td>
<td align="RIGHT">1.195</td>
</tr>
<tr>
<td align="RIGHT">13.00</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">0.958</td>
<td align="RIGHT">0.717</td>
<td align="RIGHT">0.240</td>
<td align="RIGHT">2.013</td>
<td align="RIGHT">0.977</td>
<td align="RIGHT">2.090</td>
<td align="RIGHT">0.434</td>
<td align="RIGHT">1.197</td>
</tr>
<tr>
<td align="RIGHT">14.00</td>
<td align="RIGHT">0.00</td>
<td align="RIGHT">0.958</td>
<td align="RIGHT">0.719</td>
<td align="RIGHT">0.239</td>
<td align="RIGHT">2.021</td>
<td align="RIGHT">0.979</td>
<td align="RIGHT">2.101</td>
<td align="RIGHT">0.434</td>
<td align="RIGHT">1.197</td>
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
<td align="RIGHT">0.987</td>
<td align="RIGHT">0.718</td>
<td align="RIGHT">0.268</td>
<td align="RIGHT">1.984</td>
<td align="RIGHT">1.085</td>
<td align="RIGHT">2.064</td>
<td align="RIGHT">0.175</td>
<td align="RIGHT">1.178</td>
</tr>
<tr>
<td align="RIGHT">1.25</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.977</td>
<td align="RIGHT">0.719</td>
<td align="RIGHT">0.257</td>
<td align="RIGHT">1.956</td>
<td align="RIGHT">1.066</td>
<td align="RIGHT">2.040</td>
<td align="RIGHT">0.220</td>
<td align="RIGHT">1.183</td>
</tr>
<tr>
<td align="RIGHT">1.50</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.960</td>
<td align="RIGHT">0.710</td>
<td align="RIGHT">0.250</td>
<td align="RIGHT">1.890</td>
<td align="RIGHT">1.000</td>
<td align="RIGHT">1.949</td>
<td align="RIGHT">0.286</td>
<td align="RIGHT">1.183</td>
</tr>
<tr>
<td align="RIGHT">1.75</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.925</td>
<td align="RIGHT">0.699</td>
<td align="RIGHT">0.226</td>
<td align="RIGHT">1.890</td>
<td align="RIGHT">0.950</td>
<td align="RIGHT">1.983</td>
<td align="RIGHT">0.392</td>
<td align="RIGHT">1.196</td>
</tr>
<tr>
<td align="RIGHT">2.00</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.931</td>
<td align="RIGHT">0.701</td>
<td align="RIGHT">0.229</td>
<td align="RIGHT">1.883</td>
<td align="RIGHT">0.938</td>
<td align="RIGHT">1.967</td>
<td align="RIGHT">0.404</td>
<td align="RIGHT">1.195</td>
</tr>
<tr>
<td align="RIGHT">2.25</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.933</td>
<td align="RIGHT">0.702</td>
<td align="RIGHT">0.230</td>
<td align="RIGHT">1.878</td>
<td align="RIGHT">0.930</td>
<td align="RIGHT">1.959</td>
<td align="RIGHT">0.413</td>
<td align="RIGHT">1.195</td>
</tr>
<tr>
<td align="RIGHT">2.50</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.933</td>
<td align="RIGHT">0.703</td>
<td align="RIGHT">0.229</td>
<td align="RIGHT">1.881</td>
<td align="RIGHT">0.930</td>
<td align="RIGHT">1.974</td>
<td align="RIGHT">0.414</td>
<td align="RIGHT">1.194</td>
</tr>
<tr>
<td align="RIGHT">2.75</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.935</td>
<td align="RIGHT">0.703</td>
<td align="RIGHT">0.232</td>
<td align="RIGHT">1.868</td>
<td align="RIGHT">0.914</td>
<td align="RIGHT">1.947</td>
<td align="RIGHT">0.427</td>
<td align="RIGHT">1.194</td>
</tr>
<tr>
<td align="RIGHT">3.00</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.937</td>
<td align="RIGHT">0.705</td>
<td align="RIGHT">0.231</td>
<td align="RIGHT">1.879</td>
<td align="RIGHT">0.920</td>
<td align="RIGHT">1.971</td>
<td align="RIGHT">0.425</td>
<td align="RIGHT">1.194</td>
</tr>
<tr>
<td align="RIGHT">3.25</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.936</td>
<td align="RIGHT">0.705</td>
<td align="RIGHT">0.230</td>
<td align="RIGHT">1.881</td>
<td align="RIGHT">0.919</td>
<td align="RIGHT">1.977</td>
<td align="RIGHT">0.426</td>
<td align="RIGHT">1.194</td>
</tr>
<tr>
<td align="RIGHT">3.50</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.939</td>
<td align="RIGHT">0.705</td>
<td align="RIGHT">0.234</td>
<td align="RIGHT">1.860</td>
<td align="RIGHT">0.897</td>
<td align="RIGHT">1.944</td>
<td align="RIGHT">0.442</td>
<td align="RIGHT">1.194</td>
</tr>
<tr>
<td align="RIGHT">3.75</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.941</td>
<td align="RIGHT">0.706</td>
<td align="RIGHT">0.234</td>
<td align="RIGHT">1.881</td>
<td align="RIGHT">0.911</td>
<td align="RIGHT">1.970</td>
<td align="RIGHT">0.436</td>
<td align="RIGHT">1.194</td>
</tr>
<tr>
<td align="RIGHT">4.00</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.940</td>
<td align="RIGHT">0.705</td>
<td align="RIGHT">0.235</td>
<td align="RIGHT">1.874</td>
<td align="RIGHT">0.900</td>
<td align="RIGHT">1.962</td>
<td align="RIGHT">0.443</td>
<td align="RIGHT">1.194</td>
</tr>
<tr>
<td align="RIGHT">4.50</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.941</td>
<td align="RIGHT">0.704</td>
<td align="RIGHT">0.237</td>
<td align="RIGHT">1.847</td>
<td align="RIGHT">0.871</td>
<td align="RIGHT">1.923</td>
<td align="RIGHT">0.462</td>
<td align="RIGHT">1.192</td>
</tr>
<tr>
<td align="RIGHT">5.00</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.943</td>
<td align="RIGHT">0.704</td>
<td align="RIGHT">0.239</td>
<td align="RIGHT">1.847</td>
<td align="RIGHT">0.865</td>
<td align="RIGHT">1.912</td>
<td align="RIGHT">0.470</td>
<td align="RIGHT">1.192</td>
</tr>
<tr>
<td align="RIGHT">5.50</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.941</td>
<td align="RIGHT">0.703</td>
<td align="RIGHT">0.238</td>
<td align="RIGHT">1.851</td>
<td align="RIGHT">0.861</td>
<td align="RIGHT">1.921</td>
<td align="RIGHT">0.472</td>
<td align="RIGHT">1.192</td>
</tr>
<tr>
<td align="RIGHT">6.00</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.944</td>
<td align="RIGHT">0.705</td>
<td align="RIGHT">0.238</td>
<td align="RIGHT">1.859</td>
<td align="RIGHT">0.864</td>
<td align="RIGHT">1.928</td>
<td align="RIGHT">0.473</td>
<td align="RIGHT">1.192</td>
</tr>
<tr>
<td align="RIGHT">6.50</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.946</td>
<td align="RIGHT">0.706</td>
<td align="RIGHT">0.239</td>
<td align="RIGHT">1.870</td>
<td align="RIGHT">0.869</td>
<td align="RIGHT">1.945</td>
<td align="RIGHT">0.471</td>
<td align="RIGHT">1.192</td>
</tr>
<tr>
<td align="RIGHT">7.00</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.946</td>
<td align="RIGHT">0.705</td>
<td align="RIGHT">0.241</td>
<td align="RIGHT">1.850</td>
<td align="RIGHT">0.846</td>
<td align="RIGHT">1.911</td>
<td align="RIGHT">0.488</td>
<td align="RIGHT">1.191</td>
</tr>
<tr>
<td align="RIGHT">7.50</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.949</td>
<td align="RIGHT">0.707</td>
<td align="RIGHT">0.241</td>
<td align="RIGHT">1.867</td>
<td align="RIGHT">0.855</td>
<td align="RIGHT">1.934</td>
<td align="RIGHT">0.486</td>
<td align="RIGHT">1.192</td>
</tr>
<tr>
<td align="RIGHT">8.00</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.949</td>
<td align="RIGHT">0.708</td>
<td align="RIGHT">0.240</td>
<td align="RIGHT">1.880</td>
<td align="RIGHT">0.864</td>
<td align="RIGHT">1.946</td>
<td align="RIGHT">0.484</td>
<td align="RIGHT">1.192</td>
</tr>
<tr>
<td align="RIGHT">8.50</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.949</td>
<td align="RIGHT">0.709</td>
<td align="RIGHT">0.240</td>
<td align="RIGHT">1.890</td>
<td align="RIGHT">0.870</td>
<td align="RIGHT">1.955</td>
<td align="RIGHT">0.483</td>
<td align="RIGHT">1.193</td>
</tr>
<tr>
<td align="RIGHT">9.00</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.952</td>
<td align="RIGHT">0.712</td>
<td align="RIGHT">0.240</td>
<td align="RIGHT">1.904</td>
<td align="RIGHT">0.875</td>
<td align="RIGHT">1.977</td>
<td align="RIGHT">0.482</td>
<td align="RIGHT">1.193</td>
</tr>
<tr>
<td align="RIGHT">9.50</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.953</td>
<td align="RIGHT">0.712</td>
<td align="RIGHT">0.241</td>
<td align="RIGHT">1.912</td>
<td align="RIGHT">0.874</td>
<td align="RIGHT">1.986</td>
<td align="RIGHT">0.485</td>
<td align="RIGHT">1.192</td>
</tr>
<tr>
<td align="RIGHT">10.00</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.956</td>
<td align="RIGHT">0.714</td>
<td align="RIGHT">0.242</td>
<td align="RIGHT">1.916</td>
<td align="RIGHT">0.871</td>
<td align="RIGHT">1.994</td>
<td align="RIGHT">0.486</td>
<td align="RIGHT">1.193</td>
</tr>
<tr>
<td align="RIGHT">11.00</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.959</td>
<td align="RIGHT">0.716</td>
<td align="RIGHT">0.243</td>
<td align="RIGHT">1.928</td>
<td align="RIGHT">0.875</td>
<td align="RIGHT">2.000</td>
<td align="RIGHT">0.490</td>
<td align="RIGHT">1.193</td>
</tr>
<tr>
<td align="RIGHT">12.00</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.965</td>
<td align="RIGHT">0.719</td>
<td align="RIGHT">0.245</td>
<td align="RIGHT">1.941</td>
<td align="RIGHT">0.880</td>
<td align="RIGHT">2.012</td>
<td align="RIGHT">0.492</td>
<td align="RIGHT">1.193</td>
</tr>
<tr>
<td align="RIGHT">13.00</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.968</td>
<td align="RIGHT">0.721</td>
<td align="RIGHT">0.247</td>
<td align="RIGHT">1.946</td>
<td align="RIGHT">0.876</td>
<td align="RIGHT">2.015</td>
<td align="RIGHT">0.498</td>
<td align="RIGHT">1.193</td>
</tr>
<tr>
<td align="RIGHT">14.00</td>
<td align="RIGHT">0.20</td>
<td align="RIGHT">0.975</td>
<td align="RIGHT">0.725</td>
<td align="RIGHT">0.250</td>
<td align="RIGHT">1.953</td>
<td align="RIGHT">0.874</td>
<td align="RIGHT">2.025</td>
<td align="RIGHT">0.501</td>
<td align="RIGHT">1.193</td>
</tr>
</tbody>
</table>