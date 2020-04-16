Before the existing check-in process can be redefined in a more economical way it is essential to describe, model and finally understand the current as-is process.  

![Overview of current as is process ](https://i.imgur.com/Sqk5V46.png)

The check-in process in the hotel Kaluso starts whenever a booking from the guest side is received. Usually the booking arrives through an automated E-Mail generated from an OTA (Online Travel Agency) like for example booking.com. The availability of the requested room is already confirmed  within the online travel agency portal and therefore not part of the check-in process. 

The next manual step is to create a dossier of the booking data such as room type, guest data as for example the family and first name, the street name and also the checking date. In this context a dossier is defined as a row within an excel sheet . The complete information which can be found within a guest dossier can be seen in the defined data model. The next process step, which is manual as well is to allocate a matching room number to the guest for his booked room.
Now it is time to wait until three days prior to arrival where the next two process steps are due. First all the check-in information is sent out via mail manually to the guest. A second E-Mail is sent out manually to the guest in order to request further wishes for the reserved room. The wishes are not random, it is a given list to choose from. The full detailed list can be seen in the stored data model. The answer (via Mail) with extra room requirements from the guest is not always given. Therefore, the next process step is a complex event. There are two different paths where the process can take on: 
* If the answer with the extra room requirements arrives before the check-out time within the arrival day, those requirements are also added as additional requirements to the guest dossier.   
* If no answer is given the process waits until check-out time on the arrival day of the guest has passed. 

In this context the wording “check-out time” is used because: On they of arrival the rooms can only be cleaned and prepared after the former guests have checked-out and latest at our check-out time deadline which is 11am. 

Both process paths continue into a parallel gateway where two timely events trigger the next process steps. On one hand after the guest arrival the actual core check-in is handled between the guest and the receptionist as manual tasks. Hereby the police registration form must be filled by the guest. Usually this form consists of some already existing information like the first and family name of the guest as well as some new information as for example with which means of transport the guest arrived or also his passport number. Nevertheless, the guest must fill the form manually once again with all the data required. The full details asked in a police registration form can be seen in the data model. 

Likewise, the receptionist will make a copy of the guest’s passport or identity card. Nor explicitly expressed towards the guest neither modeled in the process flow but still an important moment in the whole check-in process is when the receptionist decides whether the name in the booking matches the actual person in front of her. 
On the other hand, and in parallel to the core check-in process the whole room cleaning and room preparation for the guest happens. Once the cleaning is finished, they manually inform the receptionist that the designated room for the guest is ready, and that the final process step can be performed. This is the hand-over of the room key to the guest. One thing to mention here is that it is also possible that the room preparation is finished before the core check-in of the guest is finished. If so, the process flow still waits until also the core check-in is done. 

A few more points to explain within the as-is process would be the exception handling when a booking happens less than three days prior to the guest arrival. In this case the whole process goes straight through until the current time before arrival is reached. 

And lastly some words about the process and decision logic. Usually the decision logic should be distinguished from decision logic and a decision table should be used. Nevertheless, in this present check-in process none of the decision made is complex enough to justify a separation as discussed in detail with our supervisor. The choice of the extra room requirements involves no extra costs and therefore doesn’t trigger a payment subprocess. In our case study, this is a list where the guest can choose from the default settings, which would be run through anyway when preparing the room.



**TODO: INSERT DIAGRAM OF USED DATA**
