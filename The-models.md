<p style="text-align: justify;">The present Single Stellar Populations (SSP) models are derived from my Ph.D.'s thesis and <a title="Publications" href="https://ui.adsabs.harvard.edu/abs/2015A%26A...582A..97M/abstract">Paper II</a>. The following table (Table 1 of <a title="Paper II" href="https://ui.adsabs.harvard.edu/abs/2015A%26A...582A..97M/abstract">Paper II</a>) compiles the properties and parameter coverage of my models.The following nomenclature is used throughout the paper and the website to describe the models, e.g. MarS models use the M08 isochrones (Mar) and the Salpeter (S) IMF.</p>

Each set of models and their corresponding predictions are available by clicking the models' ID from this table. The spectral energy distributions (SEDs) can be downloaded in a zip-file from those pages in ascii format.
The nomenclature of each SED is as follows:
isochrone_IMF_sed_XXXX_H_Z_X.XXXXXXXXX_Tg_XX.XXXXXXXe+XX.fits - where XXXX tells whether those models contain C-stars or no (COMBO or NOCS respectively), H is the spectral band in which normalization occurred, Z_X.XXXXXXXXX is the metallicity in terms of Z and Tg_XX.XXXXXXXe+XX is the age in years.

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

For further information, please refer to <a title="Paper II" href="https://ui.adsabs.harvard.edu/abs/2015A%26A...582A..97M/abstract">Paper II</a>.

<table border="1" cellpadding="3" align="CENTER"><caption><strong>Single Stellar Population model properties and parameter coverage</strong></caption>
<tbody>
<tr>
<td align="LEFT"><strong>Property</strong></td>
<td align="CENTER"><strong>Characteristics</strong></td>
<td align="CENTER"><strong>Notes</strong></td>
</tr>
<tr>
<td align="LEFT">Stellar library</td>
<td align="CENTER"><em><a title="IRTF spectral library" href="https://github.com/Astro-SMG/IRTF_spectral_stellar_library/wiki/IRTF-spectral-stellar-library">IRTF spectral library</a></em></td>
<td align="CENTER"><a title="Stellar parameters" href="https://github.com/Astro-SMG/SSP_models_in_the_NIR/wiki/Stellar-library-for-SSP-modeling">Stellar parameters</a></td>
</tr>
<tr>
<td align="LEFT">Wavelength range</td>
<td align="CENTER">0.93 - 2.41 µm</td>
<td align="CENTER">J, H and K bands</td>
</tr>
<tr>
<td align="LEFT">Resolution</td>
<td align="CENTER">5.9 Å at 1.22 µm</td>
<td align="CENTER">See <a title="Publications" href="https://ui.adsabs.harvard.edu/abs/2015A%26A...582A..96M/abstract">Paper I</a></td>
</tr>
<tr>
<td align="LEFT"></td>
<td align="CENTER">7.6 Å at 1.62 µm</td>
<td align="CENTER"></td>
</tr>
<tr>
<td align="LEFT"></td>
<td align="CENTER">9.3 Å at 2.02 µm</td>
<td align="CENTER"></td>
</tr>
<tr>
<td align="LEFT"></td>
<td align="CENTER">9.7 Å at 2.27 µm</td>
<td align="CENTER"></td>
</tr>
<tr>
<td align="LEFT">Wavelength frame</td>
<td align="CENTER">vacuum</td>
<td align="CENTER"></td>
</tr>
<tr>
<td align="LEFT"></td>
<td align="CENTER"></td>
<td align="CENTER"></td>
</tr>
<tr>
<td align="LEFT">IMF</td>
<td align="CENTER">Salpeter 1955</td>
<td align="CENTER">S</td>
</tr>
<tr>
<td align="LEFT">Stellar mass range</td>
<td align="CENTER">0.15 - 100.0 M<sub>☉</sub></td>
<td align="CENTER"></td>
</tr>
<tr>
<td align="LEFT"></td>
<td align="CENTER"></td>
<td align="CENTER"></td>
</tr>
<tr>
<td align="LEFT">Metallicity range</td>
<td align="CENTER">0.70 ≤ [Z/Z<sub>☉</sub>] ≤ 0.20 dex</td>
<td align="CENTER">See <a title="Publications" href="https://ui.adsabs.harvard.edu/abs/2015A%26A...582A..97M/abstract">Paper II</a> for discussion</td>
</tr>
<tr>
<td align="LEFT"></td>
<td align="CENTER"></td>
<td align="CENTER">of the models at limits</td>
</tr>
<tr>
<td align="LEFT"></td>
<td align="CENTER"></td>
<td align="CENTER"></td>
</tr>
<tr>
<td align="LEFT">Age range</td>
<td align="CENTER">1 - 14 M<sub>☉</sub></td>
<td align="CENTER"></td>
</tr>
<tr>
<td align="LEFT"></td>
<td align="CENTER"></td>
<td align="CENTER"></td>
</tr>
<tr>
<td align="LEFT">Isochrones</td>
<td align="CENTER">Marigo et al. 2008</td>
<td align="CENTER"><a href="https://github.com/Astro-SMG/SSP_models_in_the_NIR/wiki/MarS/">Mar</a></td>
</tr>
<tr>
<td align="LEFT"></td>
<td align="CENTER">Girardi et al. 2000</td>
<td align="CENTER"><a href="https://github.com/Astro-SMG/SSP_models_in_the_NIR/wiki/GirS/">Gir</a></td>
</tr>
<tr>
<td align="LEFT"></td>
<td align="CENTER">Pietrinferni et al. 2004</td>
<td align="CENTER"><a href="https://github.com/Astro-SMG/SSP_models_in_the_NIR/wiki/BaSS/">BaS</a></td>
</tr>
</tbody>
</table>
&nbsp;

<hr />