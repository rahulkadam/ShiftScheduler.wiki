**## Purpose**
1. Shift Scheduler is a service which help's to create schedule for company.

**## Scope**
1. To replace manual shift schedule generation work to automatic.

**## Design**
**### Tool's and technology (Framework)**
Service need to build using following technology:
1. Java
2. Basic html and javascript for UI (React Framework for basic UI)
3. Rest API (Spring framework)
4. Database (H2 memory database for testing basic)

**### Java OO design : **
Following are the entity we should use for application:
1. **ShiftConfiguration **(This will get used for storing all scheduling configuration)
2. **Employee **(This will be the employee of the company who will be available for shift's)
3. **Shift **(This will be actual shift which will show at what time which shift and who(employee) will be assigned to this.
     Shift will get created based on the employee available and shift Configuration.
4. **Rule **(Currently we will support Rule validation based on the no of rule's we apply on shift.
      For now we will Hardcode rule's list for shift generation.
      In future we can provide user flexibility to select which rule's he want to apply from available.
      If we have to add any rule , we will need to create Rule's in System and add it in default ruls's List (in future we should able to support OOTB(Out of the box) Custom Rule's functionality. Our design should support this.
      For Now we will not create entity for Rule Object.) 

## Rest API :
 Design and expose API using spring boot.
1. shift/Schedule
      : API to schedule a shift and generate schedule for given configuration.
2. HomeController:
    This controller will act like MVC. to render homepage on UI. Create this resource and API

