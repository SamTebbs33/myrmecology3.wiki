Each worker ant will have an assigned behaviour that it will execute when it is in a formicarium, given the right conditions. Every species has a set of assigned *behaviour trees*, which are collections of behaviours that a worker and of that species can have.

# Behaviour trees
* Misc
    * Scavenging
* Resource gathering
    * Rock
        * Mining
    * Wood
        * Tree chopping
        * Leaf-cutting
    * Food
        * Crops
            * Harvesting
            * Plainting
            * Growing
        * Animals
* Damage
    * Mob damage

For example, if a species is assigned to the **Resource gathering** tree, then it could have any of the behaviours from the **Rock**, **Wood** and **Food** trees, but if it was only assigned to the **Damage** tree, then it could only have the **Mob damage** behaviour.