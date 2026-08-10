**Scope**  
A Musical Greeeting Card that plays Happy Birthday tune when opened. The circuit runs on a onboard non-rechargeable coin cell battery. It plays the Happy Birthday tune using a micro-controller and a piezo buzzer. The circuit uses the greeting card's opening motion as a trigger to turn on and start playing the tune. The circui will stay off when the greeting card is closed and will only turn on when the greeting card is opened, saving a significant amount of energy of the coin cell battery. The micro-controller uses basic PWM to play the Happy Birthday tune, without requiring any DSP or amplifier. It has very small for factor and very few basic components making it suitable to fit inside a greeting card and also make it economical.
May also add and LED if the battery capacity allows, this will be decided after the selection of the battery.

**Parts:**  
(Selection criteria for parts is as follows: 1) It should be available easily and everywhere, 2) It should be economical, 3) Form factor should be small)

- Microcontroller : *Puya PY32F002BF15U6TR* ( [Alibaba](https://www.alibaba.com/product-detail/Brand-New-Original-PY32F002BF15U6TR-QFN-20_1601452798819.html?spm=a2700.prosearch.normal_offer.d_title.52ff67afx2CBqr&priceId=5f1f0a5b369e43d9ab493d8aa6e1e0df) , [Emerging Technologies (India)]() )  , *ISD1612BSYR* ( [Alibaba](https://www.alibaba.com/product-detail/ISD1612BSYR-Voice-Recorder-IC-for-Industrial_1601860287043.html?spm=a2700.prosearch.normal_offer.d_title.14ce67afjEOa0H&priceId=9eee66d182cd4cb98402d5b546128534) )

- Buzzer : *MLT-8530* ( [Alibaba](https://www.alibaba.com/product-detail/Passive-Buzzer-8-5MM-MLT-8530_1601051961673.html?spm=a2700.prosearch.normal_offer.d_title.4c4767afkCocFD&priceId=eec7fad3e13548ae8360014a7594641f) , [Digikey](https://www.digikey.in/en/products/detail/same-sky-formerly-cui-devices/CMT-8530S-SMT-TR/6012407?s=N4IgjCBcoGwJxVAYygMwIYBsDOBTANCAPZQDaIALAAxwDMdIAuoQA4AuUIAymwE4CWAOwDmIAL6EATFQDsCaCBSQMOAsTIhaAOhgACAGpNWHSCACqg-mwDyqALK502AK69c4iSEkaAHAFZaKiYxIA) , [Robu (India)]() )

- Battery : *CR-2032* ( [Digikey](https://www.digikey.in/en/products/detail/wec/BR-2032-HF1N/14721471) , [Alibaba1](https://www.alibaba.com/product-detail/Panasonic-CR2032-BN-3V-Lithium-Battery_1600875196549.html?spm=a2700.prosearch.normal_offer.d_title.4dee67af5mFEgg&priceId=0f3381e182ff4d8ba7c16071e13173a9) , [Alibaba2](https://www.alibaba.com/product-detail/Wholesale-Gaonengmax-Lithium-Cell-CR2032-3V_1600774757157.html?spm=a2700.prosearch.normal_offer.d_title.4dee67af5mFEgg&priceId=0f3381e182ff4d8ba7c16071e13173a9) , [Robu (India)]() )

**Assembled PCB Height**

- PCB: 1.6 mm
- Puya PY32: O.5 mm
- Buzzer: 3 mm
- CR2032 Battery With Holder: 6.8 mm
- Resistor(0402): 0.35 mm
- Ceramic Capacitor(0402): 0.5 mm
- Tantalum Capacitor(1608): 0.85 mm
- Diode(0402): 0.35 mm
- BC547(SOT-23): 0.9 mm

Tallest Component on Front of PCB - Buzzer: 3 mm  
Tallest Component on Back of PCB - CR2032 Battery With Holder: 6.8 mm  

Total Height = Tallest Component on Front of PCB + PCB + Tallest Component on Back of PCB  
Total Height = 3 mm + 1.6 mm + 6.8 mm = 11.4 mm

