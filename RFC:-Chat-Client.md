CPSC 3600-002                                                                           Rachael Austin
Request for Comments									Evan Dorn
											Patrick Clark
											Dylan Cowden     


CPSC 3600 Project Protocol: Chat   
Abstract   
The CPSC 3600 Project Protocol (C3PP) is a stateful application-level protocol for short, encrypted message delivery between multiple clients using a server. This document provides an overview of the C3PP architecture and its associated terminology, and defines its message syntax and parsing requirements.   
 
Table of Contents   
1.	Introduction………………………………………………………………………………………………………………………………. 3   
2.	Architecture…………………………………………………………………………………………………………….................... 3   
3.	Message Format ………………………………………………………………………………………………………………………. 3   
 
1. Introduction   
The CPSC 3600 Project Protocol is a stateful application level protocol designed for short, encrypted message delivery between participating chat clients. It is designed to allow multiple clients, from different host systems, to send and receive messages via public (one to many) and private (one to one) routes. This document will describe the architecture of C3PP as well as the specific message syntax requirements.   

2. Architecture   
C3PP was created for two or more clients to securely interact with each other by sending and receiving short lines of text.   
Encrypted communication may be sent or received in either direction and at any time.    

3. Message Format   
All Client messages much begin with a command, followed by optional parameters.   
	Client-Message = command *   
The normal procedure for parsing a C3PP message is to parse the first token, separated by a space character and store it as the command to be interpreted. Remaining parts may be further tokenized as directed by the command syntax. The entire length of the Client-Message must not exceed 256 bytes. Messages are not delimited and therefore must be read within a single receive and send operation.   

To be continued…   
Also I have this in an actual document and it looks way better but ya know. I want everyone to be able to see it if they want
