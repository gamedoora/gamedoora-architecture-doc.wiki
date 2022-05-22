# Welcome to Gamedoora design doc

> Describes the overall architecture for Gamedoora backend

## Abstract 
### Gamedoora backend has a layered architecture with the following layers
- DB
- Data Access 
- Service
- Proxy
- Edge
### Each of the service, proxy and edge layers are further divided into
- API 
- Assembler
 - Config Service
- Mapper 
- DAO
- DTO 

## Services
- User
- Authentication
- Studio
- Asset Management
- Project Management 

## Database 
- Graph
  - [Neo4j](https://neo4j.com/docs/)
- Relational
  - [Postgres](https://www.postgresql.org/docs/)

## Design(s)
<details>
<summary>View Screenshots</summary>

![backend-internal](https://user-images.githubusercontent.com/12994292/169681272-692be73f-e0b3-4b7a-9d14-cd2d299c1557.png)

![Screenshot 2022-05-22 at 11 53 55 AM](https://user-images.githubusercontent.com/12994292/169681821-e50b1159-b057-410c-8030-72852959737d.png)


</details>


## Alternatives
- Three layered system without proxy or edge services
  - Discarded because the layers will not scale well when UI needs discrete pieces of data or the request data shape changes based on different clients.
  - Caching was getting coupled with services rather than being a separate entity.
 

