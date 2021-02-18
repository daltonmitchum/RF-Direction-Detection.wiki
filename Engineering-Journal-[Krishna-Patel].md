2/1/21:
* Read over all the documentation for the project from last semester
* Researched GNU radio

2/2/21:
* Installed and explored GNU radio  
* Discussed creating a SDR in Simulink for testing purposes

2/3/21:
* Researched how to use Simulink and starting and SDR
* Had a team meeting to discuss everything that needs to be done this semester.
* Updated product backlog

2/4/21:
* Picked up the HackRF radio from the RF lab.
* Attempt to connect the radio to GNU radio Companion

2/5/21:
* Installed HackRF firmware to run with GNU radio. Had some issues with the installation process, realized I was missing some libraries. 
* Researched how to make blocks in GNU radio to read the HackRF. 

2/8/21:
* Connected HackRf One to GNU radio. got a reading but it was static.
* Next is to test the block with an antenna to confirm that it is getting a correct reading at 915 MHz. 

2/9/2021:
* Picked up an antenna from the RF lab.
* Tested out the antenna, I think I'm getting a 915MHz signal will confirm with my team on the Tuesday meeting. 

2/10/2021:
* Met with Dalton to discuss what we had with the GNU radio
* Tested the HackRF One on Airspy and GNU Radio, got the same readings and tested center frequency of 102.5 to make sure we are getting correct readings. 
* First was trying WX GUI blocks but was not getting the proper audio gain and was too complex, then tried QT GUI much less complex and was able to get multiple graphs. 

2/11/2021:
* Assisted on updating some interface requirements on the SRS V1. 

2/15/2021:
* Researched how to transfer data from GNU radio to a file. Seems to be adding a couple lines of code in the Python script along with some things concerning Matlab. 

2/16/2021: 
* Updated some sections of the SDD document including GNU radio and SDR aspects.

2/17/2021: 
*Added file_sink block and connected it to the osmocom blcok in the GNU radio diagram, it will take the data collected and print it to a .dat file.

2/18/2021:
* Picked up SDR today to test out if it will print properly to the .dat file. If it does then I will convert the binary data to a readable csv file in Matlab.
  
