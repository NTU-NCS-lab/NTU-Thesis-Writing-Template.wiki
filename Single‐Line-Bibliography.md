# Generating Single-Line Bibliography
To fill the bibliography in the [NTU submission system](https://submit.tdr.lib.ntu.edu.tw/SubmitLogin.jsp), you need to remove the extra line breaks beforehand.
If you copy the bibliography from a PDF file, undesired line breaks will present.
Here provides steps to generate the single-line bibliography.
1. Remove DOI by replacing `your doi` with "".
2. Remove page numbers by replacing `\n^[0-9]+\n` with "".
3. Remove extra line break by replacing `\n^(?!\[)` with "". Remember to enable the Regular Expression:

	![image](https://github.com/NTU-NCS-lab/NTU-Thesis-Writing-Template/assets/15049638/f707d2d9-45d9-4a13-bfce-f2c12c86fe99)

Example:
```text
[9: Stone 2022] L.Stone,Queenslandcovidoutbreaksdrivespikeinubereats,deliveroo
worker injuries, May 11, 2022. [Online]. Available: https://www.abc.net.
au/news/2022-05-11/qld-covid-spike-delivery-driver-injuries
brisbane-lockdown/101052382 (visited on 01/31/2023).
[10: Starship Technologies 2014] Starship Technologies, Starship robots–your local,
community helpers, Jan. 11, 2014. [Online]. Available: https://www.starship.
xyz/the-starship-robot/ (visited on 01/28/2023).
[11: Madani and Ndiaye 2022]
B. Madani and M. Ndiaye, “Hybrid Truck-Drone Delivery Systems: A Systematic
Literature Review,” IEEE Access, vol. 10, pp. 92854–92878, 2022, ISSN: 2169
3536. DOI: 10.1109/ACCESS.2022.3202895.
[12: Ackerman 2022] E. Ackerman, What future do we want from suburban drone de
livery? suburban drone delivery absolutely works, but it may not be worth the ef
fort, Apr. 20, 2022. [Online]. Available: https://spectrum.ieee.org/wing
drone-delivery (visited on 01/31/2023).
[13: Saeed et al. 2018]
A. S. Saeed et al., “A survey of hybrid Unmanned Aerial Vehicles,” Progress in
Aerospace Sciences, vol. 98, pp. 91–105, Apr. 1, 2018, ISSN: 0376-0421. DOI: 10.
1016/j.paerosci.2018.03.007
```

Result:
```text
[9: Stone 2022] L.Stone,Queenslandcovidoutbreaksdrivespikeinubereats,deliverooworker injuries, May 11, 2022. [Online]. Available: https://www.abc.net.au/news/2022-05-11/qld-covid-spike-delivery-driver-injuriesbrisbane-lockdown/101052382 (visited on 01/31/2023).
[10: Starship Technologies 2014] Starship Technologies, Starship robots–your local,community helpers, Jan. 11, 2014. [Online]. Available: https://www.starship.xyz/the-starship-robot/ (visited on 01/28/2023).
[11: Madani and Ndiaye 2022]B. Madani and M. Ndiaye, “Hybrid Truck-Drone Delivery Systems: A SystematicLiterature Review,” IEEE Access, vol. 10, pp. 92854–92878, 2022, ISSN: 21693536. DOI: 10.1109/ACCESS.2022.3202895.
[12: Ackerman 2022] E. Ackerman, What future do we want from suburban drone delivery? suburban drone delivery absolutely works, but it may not be worth the effort, Apr. 20, 2022. [Online]. Available: https://spectrum.ieee.org/wingdrone-delivery (visited on 01/31/2023).
[13: Saeed et al. 2018]A. S. Saeed et al., “A survey of hybrid Unmanned Aerial Vehicles,” Progress inAerospace Sciences, vol. 98, pp. 91–105, Apr. 1, 2018, ISSN: 0376-0421. DOI: 10.1016/j.paerosci.2018.03.007
```