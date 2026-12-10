## November 18  -   3.0 hour
### MADE THE SCHEMATICS 

So I started with making the schematics for the for the Micropad . First I downloaded the footprint and symbol for 
hot swappable switches and integrated it to kicad then I added the Switch and added a diode to it to prevent ghosting . after that i made a 2X4 Matrix of it <br><img width="717" height="432" alt="image" src="https://github.com/user-attachments/assets/c81e6db0-b1ed-43b6-9215-0d68207a6e04" />
<br> then I routed the rows and columns for the key matrix and added the labels onto it <br><img width="816" height="508" alt="image" src="https://github.com/user-attachments/assets/65a6ec03-cdff-48ed-9c05-ebe656d18ba2" />
<br> after that I added the Rotor Encoder and added labels onto it for the rotor and the switch after that again i added symbol/footprint for the leds  and then made a connection of 8 of them  <br><img width="1171" height="161" alt="image" src="https://github.com/user-attachments/assets/4e54f52f-cd92-40af-afbe-c7d67bc1235a" />
<br>. So that we can have one led under per switch then I added the Xioa Rp-2040 as again it's footprints/symbol are not directly available so I downloaded and added it to the schematics and then I labels all the connections onto it. and at the end this is the final look of the schematics 
<br><img width="1181" height="486" alt="image" src="https://github.com/user-attachments/assets/44e5d7c3-88cc-4af1-a39f-2f1cfa895096" />
<br>

## November  18 -   2.5 hour
### MAKING THE PCB LAYOUT
So I updated the PCB layout then I stated Placing the Switch in the Particulate matrix structure . I made sure that switches are alligned properly<br> <img width="765" height="413" alt="image" src="https://github.com/user-attachments/assets/853cf848-b25e-40aa-804c-2aaf2ceb76c7" />
<br>  then I added the Diodes near to the switches they are connected to . I placed them in a way that It turn out to be easy for us to rout<br> <img width="842" height="472" alt="image" src="https://github.com/user-attachments/assets/4dc425dc-e7b1-49a3-afe1-e1555a23e07c" />
<br> after that I started placing the LEDS below the Switch one by one <br><img width="772" height="437" alt="image" src="https://github.com/user-attachments/assets/20ef1198-0743-4b8f-984c-478fa5cff6d3" />
<br> then after that I added the Rotor Encoder and the MCU to the SET  After that I added the Edge cut to it <br><img width="826" height="597" alt="image" src="https://github.com/user-attachments/assets/338d2ca3-093a-4d87-929b-e3890ca05a18" />
 <br> then after that I started added holes to it so that we could mount the pcb to the CAD using HEATSET and Screws <br><img width="626" height="485" alt="image" src="https://github.com/user-attachments/assets/aeecadc1-f76d-42ec-bebf-6f673ce1ff83" />
<br> and then after completing all this I viewed the 3d view and it was missing few Switches and the Xiao RP2040 Module <br><img width="810" height="628" alt="image" src="https://github.com/user-attachments/assets/c84aa37f-2798-40fa-a96b-9e2debf384ea" />
<br>. SO first I solved the Switch CAD issue then after that I imported the CAD of Xiao and added it to the PCB editor . So this is the final look of it 

<br><img width="867" height="557" alt="image" src="https://github.com/user-attachments/assets/340793c8-8c1b-4473-89b7-db4a38b795a3" />
<br>

## November 19  -   3.5 hour
### Routing the PCB

So After that I started up with routing the PCB first I started up routing the Colums of the Switch Matric<br> <img width="615" height="612" alt="image" src="https://github.com/user-attachments/assets/4f40f677-47b2-4d2d-910a-121a084a5920" />
<br>then after that I routed the Diodes to the Switch <br><img width="590" height="195" alt="image" src="https://github.com/user-attachments/assets/38f58991-0394-492e-b085-d55374ac31a0" />
<br> then after that I routed the Rows of the Matrix <br> <img width="1023" height="360" alt="image" src="https://github.com/user-attachments/assets/c7e5d6ed-ae71-4015-9f87-7f7787cbf105" />
<br> . I had to use vias in some places and I tried to keep the Routs as clean as possible <br><img width="1103" height="430" alt="image" src="https://github.com/user-attachments/assets/8b9b7d99-51ca-4abc-aff1-a3b8628b058d" />
 <br>then after that I started routing the LEDs rows  Data pins <br><img width="1106" height="571" alt="image" src="https://github.com/user-attachments/assets/45723c59-e551-4f71-b3d7-a5cd65d3cbe6" />
<br> again in some places I had to use via 
and after that I routed the columns of the leds data rout  <br><img width="1097" height="562" alt="image" src="https://github.com/user-attachments/assets/fe5a55ca-2c51-4e57-adea-549676f0f98f" />
 <br>. I had some issue with the schematics in between that I solved. So this is how the board looks  right now <br> <img width="1016" height="747" alt="image" src="https://github.com/user-attachments/assets/4d012120-df1a-4fbf-8372-84dd790a2ef7" />
<br>then I started routing the Rows and columns connection to the MCU and this is how it looks 
<br><img width="780" height="678" alt="image" src="https://github.com/user-attachments/assets/70887bae-6835-4f61-bd8c-468d55066210" />
 <br> then I routed the LED connection again to kepp the routs clean I used vias in some places after that at the end I routed all the connections of Rotor encoder to the MCU <br> <img width="1170" height="467" alt="image" src="https://github.com/user-attachments/assets/cc674e3e-f278-49cd-9cf7-f2a94caaee97" />
<br>and this is how it looks at the final  <br> <img width="740" height="562" alt="image" src="https://github.com/user-attachments/assets/3382c8a9-d550-4426-9765-499e38fa4f27" />
<br>

## November 19  -   1.75 hour
###  Routing 2 and solving the errors / DRC the board

Still I didn't connected the gnd and 5V supply routs because I will be using fill zone for that the top layer fill zone is GND and the bottom layer fill zone is 5V . then I updated the PCB and here is how it looks  <br> <img width="825" height="642" alt="image" src="https://github.com/user-attachments/assets/817302c0-10ee-466d-a397-ee1d3b8e020d" />
<br>after  that I saw many disconnections . So I started solving all the errors one by one many of the errors was for gnd disconnection onto leds <br> <img width="1038" height="757" alt="image" src="https://github.com/user-attachments/assets/eb434aaa-c695-4905-a3b3-8e0610d3b980" />
<br> . So I added vias onto each led gnd connection<br> <img width="210" height="106" alt="image" src="https://github.com/user-attachments/assets/b98b6b5e-cab9-4311-b3cb-3b26122da614" />
<br>
 then this is how the board looks <br> <img width="827" height="617" alt="image" src="https://github.com/user-attachments/assets/3805426b-11c2-4790-8da4-95a705fb99b0" />
<br>
 after all that then I DRC the board and still there was one disconnection <br><img width="462" height="223" alt="image" src="https://github.com/user-attachments/assets/2bff96c6-a774-465e-8cab-961f4b14e5e9" />
<br> so I solved that and this is the final look of the PCB

<br><img width="802" height="642" alt="image" src="https://github.com/user-attachments/assets/e4708b26-c2ba-4402-8a18-8e05c2832bcb" />
<br><img width="755" height="552" alt="image" src="https://github.com/user-attachments/assets/22c059a5-d920-4a2e-8196-7a47a01f818e" />

<br>

## November 20  -   3.5 hour
###  Making the CAD

SO First I imported the Step file of the PCB onto Fusion for reference then I sketched the holes for connection <br> <img width="966" height="656" alt="image" src="https://github.com/user-attachments/assets/ed0f02bc-758d-460f-a197-0e7c52f9a5fa" />
<br> after that I sketch the PCB outline with some relief space <br><img width="612" height="486" alt="image" src="https://github.com/user-attachments/assets/5056a3ae-8aba-4a4b-92a1-0c4c3e28ec28" />
 <br> after that I added a boundary size for the PCB which was 5mm  <br> <img width="595" height="515" alt="image" src="https://github.com/user-attachments/assets/fb7665d3-eb9c-4d9c-961f-560877e594db" />
<br>then I sketched the Connectors holes onto the boundry as well  and this is how it looks <br> <img width="675" height="506" alt="image" src="https://github.com/user-attachments/assets/5af301e1-3412-4a17-b94b-4dd3fa2e9af7" />
<br>and after that I moved to make the real Base CAD . For that first I extruded the base downwards and then extruded the boundary upward so to create a  space for the pcb to set in <br> <img width="896" height="673" alt="image" src="https://github.com/user-attachments/assets/553d3a2b-34a6-4199-859e-3c422f122304" />
<br>. then I sketched a box on the front side to the CAD <br> <img width="620" height="612" alt="image" src="https://github.com/user-attachments/assets/d1b1de53-3118-4478-83db-43897a399b68" />
<br> .So that we could make a cut for the xiao . SO that we could connect the USB-C to it  <br> <img width="781" height="657" alt="image" src="https://github.com/user-attachments/assets/96d7449e-2feb-46a5-9fb3-ece1681095f1" />
<br>
then after that I wanted the Micropad to be slant at an angle So I sketched the slant angle onto the side view <br><img width="942" height="613" alt="image" src="https://github.com/user-attachments/assets/b4bd2e61-e0c4-4dbf-ac15-fc376cb1b3a5" />
 <br>and made a cut onto the base<br> <img width="810" height="620" alt="image" src="https://github.com/user-attachments/assets/8cc7bb52-19e0-4460-aa9b-eb102500f656" />
<br> after that I added connector holes to the CAD for the PCB to connect in <br><img width="681" height="532" alt="image" src="https://github.com/user-attachments/assets/45c6fe68-61a3-4fec-b06f-e3da88436853" />
<br>. then I made the Sketch for the top layer of the CAD <br><img width="725" height="591" alt="image" src="https://github.com/user-attachments/assets/940296af-5197-4770-9990-bf37b4b7171d" />
<br>
then extruded it and made it place accordingly then this is how it looks <br> <img width="740" height="621" alt="image" src="https://github.com/user-attachments/assets/be4f684d-b519-4dc4-9701-2095d43cd2a4" />
<br>after that I polished the Micropad  . First I rouded all the edges and the alligned everthing well and this is how it looks

<br><img width="355" height="456" alt="image" src="https://github.com/user-attachments/assets/a9888c18-664a-434f-bdb9-85d63f73d43b" />
<br><img width="891" height="648" alt="image" src="https://github.com/user-attachments/assets/94bd9e6e-fb29-47a9-bf70-49daf267f2c0" />

<br><img width="658" height="527" alt="image" src="https://github.com/user-attachments/assets/2575cd69-68ae-4bac-be5a-2162e1060a43" />
<br>

## November 20  -   0.75 hour
###  Finalized the GitHub

So I organized all the files and uploaded it onto the GitHub then after that I made the BOM for the Micropad and then made a the Readme for it . Ya that was all and with this the projects comes to an end 

<br> <img width="1290" height="1013" alt="image" src="https://github.com/user-attachments/assets/9ace40de-f810-4c46-b5ed-20ab239af155" />
<br>

### MADE THE SCHEMATICS  -   3.0 hour
### MAKING THE PCB LAYOUT -   2.5 hour
### Routing the PCB - 3.5 hour
###  Routing 2 and solving the errors / DRC the board - 1.75 hour 
###  Making the CAD - 3.5 hour 
###  Finalized the GitHub - 0.75 
### Total - 15 hour
