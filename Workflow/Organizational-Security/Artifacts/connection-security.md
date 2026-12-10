Cisco CCNA Security; Fall Semester; Connection Security 
The question I investigated was “What information is shared when communicating through 
Telnet and SSH? How different is this information?”   
To answer this, I used wireshark and abided by the provided Netacad activity in the cisco 
approved cybersecurity lab VM.  

|Telnet|SSH|
|-----|----|
|Telnet was not extremely secure. Every input I pressed was recorded, including credentials. Nothing was encrypted. Telnet does have its place in certain legacy terminals, but should not be used outside of that usecase.| SSH sent this data too, however, SSH encrypts the data so that it cannot be viewed|
