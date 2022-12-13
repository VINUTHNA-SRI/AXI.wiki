So far we have learnt how handshake between master and slave is important for any transaction to occur.  

Here are some steps on how a write transaction can happen and what are the possible states or values for the signals involved in the write channel for successful writing of data-  

****Single data transfer**** 

> **Handshaking**  

* Master sends _AWADDR_(address on which write to be performed) with _AWVALID_ to be _high_  mentioning it's a valid address.
* Slave asserts _AWREADY_ informing it is ready to accept the operation.  

> **Data transfer** 

* In the next clock cycle after _AWREADY_ is high or after some clock cycles slave asserts _WREADY_ .
* Master transfers WDATA with WVALID high.
* Master also asserts WLAST to be high as it is single data transfer.  
* Slave responds with BRESP with BVALID high whenever the master asserts BREADY to be high.  

**Multiple data transfers with a burst**  

* While the handshaking in progress, starting address of the burst AWADDR, burst type AWBURST, burst length AWLEN, burst size AWSIZE are sent to the slave. 
* In the next step, master sends WDATA in the number of cycles as the number of data transfers mentioned before with WVALID high.
* Also, it asserts WLAST for the last data transfer.  
* Slave responds later after all the data transfers are complete.  

>**Note**  
BRESP is sent from slave after the whole burst transaction is complete and not for each data transfer. 


  

 
 

  
 
