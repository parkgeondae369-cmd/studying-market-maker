**[11.1 introduction]**
<br>1. library components mostly act as building blocks for more powerful library facilities
<br><br><br>**11.2 Resource Management**
<br> 1. resources : acquired and later released. ex) locks, socket 
<br>>> standard library components are designed not to leak resources :by using constructor/destructor.
<br><img width="450" alt="image" src="https://github.com/user-attachments/assets/5095a198-aca2-446c-8b3e-c0ab2ad4aca6" /><br>
<br>>> The thread proceeds after acquiring the mutex m.
<br>>> when the thread of control leaves f(),unique_lock’s destructor releases the mutex <br><br><br>
**11.2.1 unique_ptr and shared_ptr**
<br>

