As you have seen, XTracer has a lot of settings in Details panel!

![image](https://github.com/user-attachments/assets/cbe64233-d641-430e-89e7-f5a285ed428c)

***

DetectTraceType - determines which collision type you will use (TraceByChannel, TraceByObjectType, or TraceByProfile)!

***

DetectIgnoredActorClasses - determines which Actors will not be detected by XTracer! You can also call the AddTracerIgnoredActor function to specify existing Actors in the Runtime!

***

CheckIntersections - checks for collisions between the Hit and GetXTracerStartLocation, if there is any obstacle - this Hit will not be detected! This is usually used to prevent the player from being able to damage enemies through walls!

![image](https://github.com/user-attachments/assets/cc857185-2948-4104-b026-ddf1e9561e59)

***

DuplicatesRemoveType - If “Actor” is selected, XTracer will delete all identical Actors it detects! This is usually used to avoid dealing damage twice (or more) to the same Actor! 

If “Component” is selected, XTracer will remove all identical Component it detects! In this mode, XTracer can detect the same Actor multiple times, but there will always be different components! For example XTracer will detect a SkeletalMeshComponent and a CapsuleComponent of the same Actor! 

If you select None, XTracer will give all hits every frame!

***

The rest of the settings are responsible for Debug!

![image](https://github.com/user-attachments/assets/205e073b-f1e0-44ac-8942-f255278cb232)

