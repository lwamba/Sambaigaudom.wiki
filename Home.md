Welcome to the Sambaigaudom wiki!



THE UNIVERSITY OF DODOMA
 

COLLAGE OF INFORMATICS AND VIRTUAL EDUCATION

GROUP ASSIGNMENT
COURSE: WIRELESS NETWORK
 CODE: TN 310
LAB ASSIGNMENT




S/N	NAME	REGISTRATION NO	DEGREE PROG
1	MAKWESHENI, WINSTONE J	T/UDOM/2013/04760	BSc TE
2	MUSA, ELISON	 T/UDOM/2013/04788	        BSc TE
3	LWAMBA FRANCIS	 T/UDOM/2013/04821	        BSc TE
4	DENNIS MUSHI	 T/UDOM/2013/04089	        BSc CE
5	MOSHI, FRANCIS B T/UDOM/2013/04803	BSc TE





ANSWRS TO LAB_1
1.	Network topology is in the Network Description File (NED) file

2.	In our network there  two nodes and two links 

3.	The initialize () function used to bootstrap the tic-toc -tic-toc process one of the modules need to send message first and the other modules receive the message.

4.	The handleMessage () function is called whenever a message arrive at the module. Here we just send it to the other module, the message will bounce the two modules.

5.	The send () simulation kernel call is used to send the message out of the module.

6.	The define_module () macro used to provide the code of two methods: initialize () and handlemessage ().
This macro cannot be used .h files because it is not one of the c++ library.

7.	 we can use another send () function right after the first send () because in the handlemessage () fuction it receive and bounce the message back to the module after a 100ms propagation delay.

8.	 (a) after locating the following code in the initialize() function 
                   cMessage *msg = new cMessage("tictocMsg");
                    send(msg, "out");




