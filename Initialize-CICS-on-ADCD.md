# How to initialize CICS on ADCD z/OS 1.10:
--
pastebin version: http://pastebin.com/50P1q6j0
--
# 1. First install z/OS
     Follow this awesome tutorial http://pastebin.com/raw/umhdBsPu

	Ps: in the communication section, use rather this configuration :
 
		MAKE IT LOOK LIKE THIS:

				000090 DEVICE CTCA1 CTC e20
				000091 LINK CTC1 CTC 1 CTCA1
				000092
				000093 HOME
				000094    192.168.0.210  CTC1
				000095
				000096 GATEWAY
				000097    192.168.0.211  = CTC1 1492 HOST
				000098
				000099 DEFAULTNET 192.168.0.211 CTC1 1492 0
				000100 START CTCA1

	Access FTP on 192.168.0.211 to see if it works.

##2. Start CICS via MVS console

   In The c3270 You Opened first type: S CICSTS32
   
##3. Launch CICS via VTAM
   Open a new c3270 console and choose CICS.
   Clear the screen and type CEMT
   It should display the pannel "Discard, Inquire, Perform, Set"
   
##4. Stop CICS
   In The c3270 You Opened first type: F CICSTS32,CEMT P SHUTDOWN IMM
   
##5. (optionnal) Activate SPOOL options
   ### 5.1 Change the SIT table

	   To activate the spool option in order to submit a JOB through CICS you should alter the SIT table.
	   The source for the default one is located in DFH320.CICS.ADFHSAMP(DFHSIT$$)
	   
	   Change the line 76000 from "SPOOL=NO"  to SPOOL=YES.
	   Ps : First use ISPF menu 3.4 to locate DFH320.CICS.ADFHSAMP.
			Type "e" in the space left to the DATASET's name
			then type "e" left to the dataset's DFHSIT$$ name.

   ###5.2 Compile new SIT table
		
       Submit the following JOB to compile the SIT table
       	
       //CICSASM JOB (1234566),CLASS=A
       //*
       //JCLLIB JCLLIB ORDER=DFH320.XDFHINST
       //ASMTAB EXEC PROC=DFHAUPLE,NAME=SDFHAUTH
       //*
       //ASSEM.SYSUT1 DD DISP=SHR,DSN=DFH320.CICS.ADFHSAMP(DFHSIT$$)
       //
		
       
       The new SIT table is produced in DFH320.CICS.SDFHAUTH(DFHSIT)
		
   ###5.3 Replace the existing SIT Table

       Open the PDS DFH320.CICS.SDFHAUTH ("e" left to the name of the PDS when using ISPF menu 3.4)

       Put "/" in front of DFHSIT6$ and choose the rename option to give it another name (DFHSIT5$ for instance)
       same for DFHSIT but this time make it DFHSIT6$
	
   ###5.4 Stop CICS and Start it again	

       F CICSTS32,CEMT P SHUTDOWN IMM

       (wait 30 seconds)

       S CICSTS32