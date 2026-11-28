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

```
software-eng-petclinic/
├── src/                -> code
├── docs/
│   ├── usecase/        -> usecase diagrams
│   ├── class/          -> class diagrams
│   ├── sequence/       -> sequence diagrams
│   ├── activity/       -> activity diagrams
│   └── screenshots/    -> screenshots of the app
└── README.md           -> read me
```

## Diagrams
### Use-case diagram
![Use case](docs/usecase/usecase_png.png)

### Class diagram
![Class](docs/class/classdiagram_png.png)

### Sequence diagrams
![Find owner](docs/sequence/FindOwner/FindOwner_sequence.png)
![Find vets](docs/sequence/FindVet/FindVet_sequence.png)

### Activity diagrams
![Find vets](docs/activity/FindVet/FindVet_activity.png)
![Find owner](docs/activity/FindOwner/findowner_activity.png)


## Conclusions
### Overall quality of the project
Overall the code was organized in clear parts (it was seperated into three parts : controller m repositories and model) and easy to understand and it used model classes that represents the entities (owner , pet , vets ,,,) .also the project is easy to run (it uses a database saved in the memory that gets filled on the startup) so we didnt need any extra setup but its a very light project : no login , no roles , limited feautures
### How the UML diagrams helped
the diagrams help you take a look at your project in general which would give you a clear idea about how the user experience would be with your website / application 
some stuff i noticed after only drawing the diagram :
1. owner are composed of pets so deleting the owner would also mean the deleting of the pets
2. the controller always take the informations from the repository 
3. if the page number in vet tab is less than 0 of more than the max it redircts the user to the page number 1

also each diagram showed me a different side of the project (use case showed why would u use this application , class diagram showed me how the code was structured and the sequence diagram the steps of the workflow of the systems in its order and how calls run between the objects , activity diagram showed the steps too but also the decisions  of the process )

### Room for improvement
there is plenty room of imporvement :
1. such as adding login user roles : so only authorized staff would be able to add owners 
2. add more features such as deleting the owners or pets


