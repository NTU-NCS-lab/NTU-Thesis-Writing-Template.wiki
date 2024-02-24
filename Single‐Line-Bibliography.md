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
[1: Dolan 2022] S.Dolan, Thechallenges of last mile delivery logistics and the tech solutions cutting costs in the final mile, Jan. 12, 2022. [Online]. Available: https://www.businessinsider.com/last-mile-delivery-shipping-explained?IR=T (visited on 01/28/2023).
[2: Mangiaracina et al. 2019]R. Mangiaracina et al., “Innovative solutions to increase last-mile delivery efficiency in b2c e-commerce: A literature review,” International Journal of PhysicalDistribution & Logistics Management, vol. 49, no. 9, pp. 901–920, Jan. 1, 2019,Publisher: Emerald Publishing Limited, ISSN: 0960-0035. DOI: 10.1108/IJPDLM02-2019-0048.
[3: 翁世航2022] 翁世航, 豪大雨沖斷台 7 線，宜蘭明池山莊300多人已受困3天，救災人員徒步20公里送藥品與物資上山,Oct.19,2022. [Online]. Available: https://www.thenewslens.com/article/159044 (visited on01/31/2023).
[4: Issa 2023] T. M. Issa, Top 5 most devastating earthquakes: From sichuan to haiti,latest in turkey and syria, Feb. 7, 2023. [Online]. Available: https://english.alarabiya.net/features/2023/02/06/Top-5-most-devastatingearthquakes-From-Sichuan-to-Haiti-latest-in-Turkey-and-Syria(visited on 03/02/2023).
[5: Wu et al. 2022]G. Wuet al., “Collaborative Truck-Drone Routing for Contactless Parcel DeliveryDuring the Epidemic,” IEEE Transactions on Intelligent Transportation Systems,vol. 23, no. 12, pp. 25077–25091, Dec. 2022, ISSN: 1558-0016. DOI: 10.1109/TITS.2022.3181282.
[6: 何立雯2021] 何立雯, 雙 11 包裹塞爆倉庫！物流哥累到快吐血網一看超心虛, Nov. 13, 2021. [Online]. Available: https://www.chinatimes.com/realtimenews/20211113001726-260405?chdtv (visited on 01/28/2023).doi:10.6342/NTU202400588177
[7: Dolan 2022] S. Dolan, Crowdsourced delivery explained: Making same day shipping cheaper through local couriers, Apr. 15, 2022. [Online]. Available: https://www.insiderintelligence.com/insights/crowdsourced-deliveryshipping-explained/ (visited on 01/31/2023).
[8: 楊竣傑2021] 楊竣傑, 搶單亂竄致事故頻傳已成交通高風險因子，地方無法越區辦案外送亂象須中央出手, Jan.13,2021. [Online]. Available:https://www.businesstoday.com.tw/article/category/183027/post/202101130022 (visited on 01/28/2023).
[9: Stone 2022] L.Stone,Queenslandcovidoutbreaksdrivespikeinubereats,deliverooworker injuries, May 11, 2022. [Online]. Available: https://www.abc.net.au/news/2022-05-11/qld-covid-spike-delivery-driver-injuriesbrisbane-lockdown/101052382 (visited on 01/31/2023).
[10: Starship Technologies 2014] Starship Technologies, Starship robots–your local,community helpers, Jan. 11, 2014. [Online]. Available: https://www.starship.xyz/the-starship-robot/ (visited on 01/28/2023).
[11: Madani and Ndiaye 2022]B. Madani and M. Ndiaye, “Hybrid Truck-Drone Delivery Systems: A SystematicLiterature Review,” IEEE Access, vol. 10, pp. 92854–92878, 2022, ISSN: 21693536. DOI: 10.1109/ACCESS.2022.3202895.
[12: Ackerman 2022] E. Ackerman, What future do we want from suburban drone delivery? suburban drone delivery absolutely works, but it may not be worth the effort, Apr. 20, 2022. [Online]. Available: https://spectrum.ieee.org/wingdrone-delivery (visited on 01/31/2023).
[13: Saeed et al. 2018]A. S. Saeed et al., “A survey of hybrid Unmanned Aerial Vehicles,” Progress inAerospace Sciences, vol. 98, pp. 91–105, Apr. 1, 2018, ISSN: 0376-0421. DOI: 10.1016/j.paerosci.2018.03.007
```