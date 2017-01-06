# Introduction
YARM uses specific words to define concepts within the model. The ERM domain uses a number of terms in subtly different ways, and finding ways to address this is important. One approach is to adopt terms and try to shift interpretations, another is to choose new words which are not overloaded with existing meaning. Both approaches have pros and cons. Here we're setting out definitions of the terms we use in the model, please try to hold these definitions in mind when looking at the system/code. The meanings may be subtly, or not-so-subtly different to similar systems.

# Terms
 
## Agreement

### Agreement: Definition
An agreement is a contract between a vendor and a [Host Organisation](#host-organisation) (eg an Instituion). An agreement is a list of [Resource](resource)s

### Agreement: Synonyms
* Subscription (EG From KB+)
* Agreement (EG From Coral)

## Resource

### Resource: Definition
A resource is an occurrence of a [Title-Instance](#title-instance) which represents access to that Title-Instance. A Resource may be linked to an [Agreement](#agreement), which itself may manage many Resources. A Resource is more than just a Title-Instance because it tracks the availability of that Title-Instance to the Host Organisation.

### Resource: Synonyms
* TIPP (KB+, GoKB)
* Resource (Coral - partially)

## Host-Institution

### Host-Institution: Definition
A Host Institution is a tenant in the yarm system. It represents the legal entity holding access to resources, and is most often an academic institution named on agreements as holding the rights to access any title-instances identifed as resources within that Host-Instituion.

## Title-Instance

### Title-Instance definition

A specific instance of a [Work](#work) -- For example, the physical copy of the first edition of the book "Brain of the Firm" by "Beer, Stafford"; the electronic version of journal "3D Research". 

## Work

### Work: Definition

An abstract concept that groups together all the different instances of a specific intellectual output. Works are used to relate different editions of books and/or different format versions of the same item. YARM is loosely based around / informed by bibframe semantics -- Work -> Instance -> Item, which maps very roughly on to Work -> Title-Instance -> Resource in terms of these definitions.