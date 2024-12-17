I'm going to do this in my player character, open it and add **XTracer** Component:


![image](https://github.com/user-attachments/assets/1310564a-95f7-4bc8-a5ae-ef141371bf4d)

***

I attached an XTracer to my weapon's StaticMesh.

![image](https://github.com/user-attachments/assets/98ffdfd7-39a0-42b7-b941-faa9ec1d26e8)


***

Then open ClassSettings panel and add XTracerInterface

![image](https://github.com/user-attachments/assets/6a1bbb09-b4e8-48ea-82ce-721170de9fc4)

![image](https://github.com/user-attachments/assets/57813404-abc5-47a3-9355-622ca0fa4644)

After that you will have two functions (GetXTracerStartLocation, GetXTracerEndLocation)

![image](https://github.com/user-attachments/assets/4c8425ea-3699-4297-9c28-cb9e4a22b36b)

***

Open the GetXTracerStartLocation function and specify the current location:

![image](https://github.com/user-attachments/assets/10e337db-0c3e-41d3-b82d-d2a33dc12991)

***

Then open the GetXTracerEndLocation function and specify the XTracer location:

![image](https://github.com/user-attachments/assets/efc1d954-5245-4de9-81ef-e70e2f74ea24)

***
GetXTracerStartLocation - determines where the trace will start from! Usually it is either the current position of your player/AI (you can also specify here the location of your sword, so that traces will start where the weapon starts).

GetXTracerEndLocation is the end point of the trace! This is usually the end of the weapon!

***



