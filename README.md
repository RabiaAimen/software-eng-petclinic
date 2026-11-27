# Software Engineering – Spring PetClinic

Spring PetClinic website, used for software engineering module practice
(UML modeling)

**Original project:** [spring-projects/spring-petclinic](https://github.com/spring-projects/spring-petclinic)
(Apache License 2.0). (credit)


this repository is used only for educational purposes 


## How to run
1. Install Java 17 or newer.
2. In the project folder, run: `mvnw spring-boot:run`
3. Open http://localhost:8080

## Repository structure
​```
/src                       -> application code
/docs
   /diagrams
      /usecase             -> use-case diagram
      /class               -> class diagram
      /sequence            -> sequence diagrams 
      /activity            -> activity diagrams 
   /screenshots            -> screenshots of the application
README.md                  -> read me
​```

## Diagrams
### Use-case diagram
![Use case](docs/diagrams/usecase/usecase_png.png)

### Class diagram
![Class](docs/diagrams/class/classdiagram_png.png)

### Sequence diagrams
![Find owner](docs/diagrams/sequence/FindOwner/FindOwner_PNG(sequence).png)
![Find vets](docs/diagrams/sequence/FindVet/FindVet_png(sequence).png)

### Activity diagrams
![Find vets](docs/diagrams/activity/FindVet/FindVet_PNG(activity).png)
![Find owner](docs/activity/FindOwner/findowner_png(activity).png)


## Conclusions
### Overall quality of the project
Overall the code was organized in clear parts (it was seperated into three parts : controller m repositories and model) and easy to understand 
### How the UML diagrams helped
the diagrams help you take a look at your project in general which would give you a clear idea about how the user experience would be with your website / application 
some stuff i noticed after only drawing the diagram :
    1 - owner are composed of pets so deleting the owner would also mean the deleting of the pets
    2 - the controller always take the informations from the repository 
    3 - if the page number in vet tab is less than 0 of more than 99 it redircts the user to the page number 1

### Room for improvement
there is plenty room of imporvement such as adding login and user roles so only authorized staff would be able to add owners 

add more features such as deleting the owners or pets

