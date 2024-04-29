Link: https://github.com/TCNJ-degoodj/project-group07/blob/master/docs/CSC 315 - Collab Project - III - Database Model.pdf
# Summary
### Develop an ER Diagram:
- Show all entities and the relationships between them. Be sure to clearly specify aggregation, composition, specialization / generalization, and multiplicities.
- Show attributes for each entity and relationship (where applicable).
- For each entity, indicate which attribute(s) form the primary key.
- Use the correct notation for all the diagrams in this assignment
- Map the ER diagram to a relational schema
- Specify the primary keys and show the foreign key relationships between the relations

### Entities
* Goat
* Weight
* Note
### Attributes
* EID, Visual tag, Status (Current, Dead, Off Farm, Sold), DoB, Gender
* WeightID, Type, WeightValue, Date
* Note, NoteID, CreatedDate, NoteText
### Relations
* Parent_Of (Recursive between Goat)
* DamOrSire (is Goat A the Dam or Sire of Goat B)
* Weighed (Goat – Weight)
* Has (Goat – Note)

### Note
* Types of Weight
* Birth weight
* Weaning weight
* Winter weight
* Last Weight (Current?)
* Sale weight

### Estimate the following:
- Initial database size (estimated number of records * average size of a record)
- Search types and estimated number of searches required per query
- Based on the discussions, develop a complete UML Use Case diagram to model at least two representative user interactions with your proposed graphical user interface (GUI)
### Use Case diagram should:
- Summarize the details of your system's users (actors) and their interactions with your system.
- Represent goals that your system helps those actors achieve.
- Describe the scope of your system.
- Use an appropriate UML Use Case diagramming tool
- Based on the discussions, refine the textual use cases from the previous phase that describe at least two
representative user interactions with your proposed graphical user interface. They should complement the UML Use Case diagram