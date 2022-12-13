So far we have learnt how handshake between master and slave is important for any transaction to occur.  

Here are some steps on how a write transaction can happen and what are the possible states or values for the signals involved in the write channel for successful writing of data-  

## **Single data transfer**

**Handshake**  

* Master sends **_AWADDR_**(address on which write to be performed) with **_AWVALID_** to be _high_  mentioning it's a valid address.
* Slave asserts **_AWREADY_** informing it is ready to accept the operation. Now that the handshake is done it is ready for data transfer.

**Data transfer** 

* In the next clock cycle after **_AWREADY_** is high or after some clock cycles slave asserts **_WREADY_** indicating it is ready.
* Master transfers data in **_WDATA_** bus with **_WVALID_** high.
* Master also asserts **_WLAST_** to be high as it is single data transfer.  
* Slave responds with **_BRESP_** with **_BVALID_** high whenever the master asserts **_BREADY_** to be high indicating the success or failure of write transaction.  

## **Multiple data transfers with a burst**  

* While the handshaking in progress, starting address of the burst **_AWADDR_**, burst type **_AWBURST_**, burst length **_AWLEN_**, burst size **_AWSIZE_** are sent to the slave. 
* In the next step, master sends **_WDATA_** in the number of cycles as the number of data transfers mentioned before with **_WVALID_** high.
* Also, it asserts **_WLAST_** for the last data transfer.  
* Slave responds later after all the data transfers are complete.  

>**Note**  

* **_BRESP_** is sent from slave after the whole burst transaction is complete and not for each data transfer.   
* **_READY_** signals can be sent without or with respect to the **_VALID_** signals of the source.


## **Transaction Ordering Rules** 

* Write data must follow same order as the addresses that are transferred with **_AWADDDR_** signal.
* Transactions with different IDs can complete in any order.  
*  A master can have multiple outstanding transactions with the same ID, but they must be 
performed in order and complete in order.    


  

 
 

  
 
