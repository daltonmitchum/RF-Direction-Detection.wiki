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
* Researched how to transfer data from GNU radio to a file. Seems to be adding a couple of lines of code in the Python script along with some things concerning Matlab. 

2/16/2021: 
* Updated some sections of the SDD document including GNU radio and SDR aspects.

2/17/2021: 
* Added file_sink block and connected it to the osmocom block in the GNU radio diagram, it will take the data collected and print it to a .dat file.

2/18/2021:
* Picked up SDR today to test out if it will print properly to the .dat file. If it does then I will convert the binary data to a readable .txt file in Matlab.

2/19/2021: 
* file_sink block works properly data was transferred to a .dat file for now. It is in a binary format will have to use Matlab to convert the data.
* The only thing I see is that it's a lot of data as when running the program for 5 seconds makes the .dat file 200 MB. When running for 5 minutes it made the file size to 2 GB.

2/21/2021:
* Converted data from the .dat file into a readable complex numbers  Matlab since the files are so large it takes some time to convert. Also for testing purposes to make sure the data converted is correct I plotted the data and it seems correct. 

2/22/2021:
* Transferred the data converted to a .txt file. Not sure if this is exactly what they need or the format they need it in; will ask in the meeting and make any changes necessary. 

2/23/2021:
* Spoke to my team and Liu about the data, might shorten the bandwidth to get exactly what we need or condense the amount of data recorded. 

2/24/2021: 
* Had a team meeting to discuss the Sprint Demo presentation. Created slides for the Sprint 1 Demo.

2/25/2021:
* Sprint 1 Demo Presentation 

3/3/2021:
* Updated SRS, included more requirements along with adding user cases and some nonfunctional requirements. 
* Looked into frequency modulation in GNU radio. 
* Tested some new things out after adding the Complex to Mag^2 block. 

3/5/2021:
* Met up with Dalton to explain what I have and what's left to be done. Emailed him the files I had. 

3/8/2021:
* Updated all sections on the Test Plan included the new requirements that were added to the SRS. 

3/9/2021: 
* Did some more research on how to do frequency modulation, as what I currently have works but it messes with the output a little. When listening to the audio it will cut off instead of having a continuous stream. May have to try Complex to Mag instead of Mag^2. Will meet with Dalton about it and discuss it. 
* Updated test cases on the test plans for hardware and software requirements. 
* Look into creating a simulated wave in Simulink for testing purposes. 

3/10/2021:
* After having the team meeting, it seems like the frequency modulation I had before will work for what we need. 
* Also spoke about how since everything is going to be in Python I'll be changing the file conversion in Matlab to Python so I'll start working on that. * GNU radio is already on Python so no changes will be needed there. 

3/11/2021:
* Worked on converting the file_sink file from GNU radio on Python. I was struggling trying to figure out how to convert the unreadable binary to something readable. 
* Did some research and found that you can use NumPy to read and convert files to any form needed.
* I got it to convert it into floating numbers in a 1D Array. 

3/12/2021:
* Met up with Dalton to get GNU radio installed on his computer. 
* Worked on converting the floating-point numbers to complex numbers. Checked to make sure the output was correct by matching it to the values converted from Matlab. 

3/15/2021:
* Updated certain sections on the SDS for version 2 that is due on Thursday.

3/16/2021:
* Spoke with Dr. Rojas about what we need for the SDR and if the HackRf One is working properly for what we need. He also said that we might have some difficulty installing GNU Radio on Raspberry Pi 3. Could possibly be ordering Raspberry Pi 4 instead for GNU radio to work properly. 

3/17/2021: 
* Updated Test Plan added necessary figures in the document. 
* Had our group meeting to discuss any updates or roadblocks we were having. 
* Also met up with Dr. Rojas to pick up my key for the RF lab. 

3/23/2021:
* Had our bi-weekly scrum meeting. Not many changes since we are meeting up in person to discuss everything that has been done or what needs to be done. 

3/24/2021:
* Rojas notified us that the Raspberry Pi 4 came in so we can begin installing the OS system along with GNU radio on it. 
* Team meeting discussing what we have done so far and what needs to be done next. 
* Added my slides in the Sprint 2 demo presentation.

3/25/2021:
* Sprint 2 Demo Presentation. 

3/30/2021:
* Updated Sprint Backlog. 
* Look into what Ryan has for the GUI. 

3/31/2021:
* Emailed the Python GUI code to Robert.
* PLayed around with the code to see what everything does. Adjusted the format slightly to fit my screen, not sure if it was because of my screen or it will have to be readjusted again for the Raspberry Pi Screen.
* Trying to brainstorm ideas of what can be done with the GUI
* Trying to import direcitonOfArrival values from one file to the GUI file. 

4/5/2021:
* Created Test Plan V2 updated all the requirements that have been tested and have been passed.

4/6/2021:
* Met up with Dalton to make sure the GNU radio files work properly on the Raspberry Pi 4.
* Made sure the files are still printing correctly and edited the file names to be more applicable to the project instead of test files. 

4/8/2021:
* Updated SRS and SDS since the Final versions are due on the 13th. The SRS is a pretty short document because the requirements of the system are pretty straight forward and not much else can be added. There are also some components of the system that I don't know all the details so I have asked my group members to fill in those gaps. Included more requirements that were met but not added to the SRS. Added more figures to the SDS to explain the system such as schematics and PCB prints. 
* Will be meeting up with Dalton on Sunday to figure out a .txt editor that will work with the Raspberry Pi since we were having issues with it reading the file on Tuesday.
* Will be meeting up with Robert to figure out a way to integrate all the python code to work simultaneously. Currently having problems getting the code to read the direction value that Python code returns.  

4/11/2021:
* Sent Dalton some links that might help him troubleshoot the UTF-8 file coding error we were getting since I could not meet up with him. 
* Spoke with Robert and rescheduled to meet up on Wednesday to figure out how to combine all the code. 

4/12/2021:
* Put finishing touches on the SDS and SRS including the system architecture diagrams and internal communications figures it's just missing some hardware requirements which I spoke to my group about and they will add to it before turning it in tomorrow.  
* I think I got the return value of doa (direction of arrival) to the GUI file. Asked Ryan what his test angle was to confirm the code I've written is getting the correct value. It was not the correct value. I do see where my mistake was, I need to somehow initiate a DirectionCalculation loop in order to continuously receive the direction of arrival (doa) 
* Meeting up with Ryan to get a better idea of what he had in mind when he was writing the code. I'm still a bit confused about the TestCase files and how that would correlate with the file the GNU radio prints out. 

4/13/2021:
* Uploaded the final versions on the SDS and SRS.
* Will implement a while loop into the GUI file to initiate the DirectionCalcuation file. Which will return doa to the GUI file and display the direction or vice versa. 

4/14/2021:
* Worked on trying to get the python files to run simultaneously, or even combine the code together. Got the direction calculation file working with the python GUI file by importing the functions.
* Updated Test Plan with new requirements that the SRS was updated with. 
* Met up with Ryan and Robert and discussed what the next steps will be to finish up the software side of the system.
* Robert and I will know work on the process and of transferring data from one file to another. Basically, we will sample the data continuously from the SDR while the antennas are being switched. The data will be stored in 8 arrays, one for each antenna, and then convert the binary into floating-point numbers. Take the average of each array and those will be the 8 gains for the corresponding antenna. The rest is done already which is reading the file and calculating the direction of Arrival

4/15/2021:
* Change my conversion file slightly to fit what we need now. Basically changing the complex 1D array into a floating-point 1D array. 

4/19/2021:
* Updated all the tables and requirements in the Test Plan. Test Plan is ready to be submitted tomorrow. 
* Met up with Robert to work on all the Python code and combine it all together we have something that might work but have no way of testing it right now. Also will send him my python files that are separate but need to be uploaded to the Raspberry Pi. 

4/22/2021:
* Uploaded all the python code I had onto GitHub. 

4/27/2021:
* Created slides for the presentation on Thursday.

4/28/2021:
* Team meeting discussing what will be presented in what order.

4/29/2021:
* Final presentation day. 
