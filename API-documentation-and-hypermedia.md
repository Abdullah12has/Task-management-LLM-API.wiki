# Important information for Deadline 4


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 4** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this chapter, the students&nbsp;<strong>must modify their API to use hypermedia following REST principles and document their RESTful API. The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. Note that if you do not meet Minimum Requirements this section wont be evaluated.</strong>

<h3>SECTION GOALS: </h3>
<ul>
<li>Understand connectedness and/or hypermedia</li>
<li>Write API documentation</li>
</ul>

<p>
	You have two options:
		<ol>
			<li>Implement the API using a non-hypermedia format (RESTful CRUD). In this case, it is recommended that all your resources are connected (linking to other resources). <strong>Anyhow, you cannot get full points in this section if you do not design your API using an hypermedia format</strong></li>
			<li>Using an hypermedia format. Lots of examples provided in Exercise 3. You can get full points. In this case you need to clearly include in the documentation a profile with link relations and semantic descriptors.</li>
		</ol>

</p>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 18 points)</strong>
</summary>

<bloquote>
You can get a maximum of 18 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Hypermedia
## Resource relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Include a state diagram of your application, with all the application states. Each resource must be an application state. Describe also the state transitions. To build this diagram you should reuse the diagram created in DL1. You can use online tools such as <a href="https://www.draw.io/">draw.io or <a href="https://www.lucidchart.com/">lucidchart</a> to create the diagrams. You have an example in the following image

<img src="uploads/448d6edbd82d4784e9aff04dcbb1c60c/Forum_state_diagram.png"></img>

</bloquote>

</details>

---

:pencil2: *Draw here your state machine diagram*



```mermaid
stateDiagram-v2
    [*] --> Unauthenticated

    state Authenticated {
        [*] --> UserOperations
        [*] --> TaskOperations
        [*] --> TeamOperations
        [*] --> ProjectOperations
        [*] --> MiscOperations
        
        state UserOperations {
            [*] --> ListUsers : GET /users
            ListUsers --> ViewUser : GET /users/{user_id}
            ListUsers --> CreateUser : POST /users
            CreateUser --> ViewUser
            ViewUser --> UpdateUser : PUT /users/{user_id}
            UpdateUser --> ViewUser
            ViewUser --> DeleteUser : DELETE /users/{user_id}
            DeleteUser --> ListUsers
        }
        
        state TaskOperations {
            [*] --> ListTasks : GET /tasks
            ListTasks --> ViewTask : GET /tasks/{task_id}
            ListTasks --> CreateTask : POST /tasks
            CreateTask --> ViewTask
            ViewTask --> UpdateTask : PUT /tasks/{task_id}
            UpdateTask --> ViewTask
            ViewTask --> DeleteTask : DELETE /tasks/{task_id}
            DeleteTask --> ListTasks
        }
        
        state TeamOperations {
            [*] --> ListTeams : GET /teams
            ListTeams --> CreateTeam : POST /teams
            CreateTeam --> ViewTeam
            ViewTeam --> UpdateTeam : PUT /teams/{team_id}
            UpdateTeam --> ViewTeam
            ViewTeam --> DeleteTeam : DELETE /teams/{team_id}
            DeleteTeam --> ListTeams
            
            state TeamMemberOperations {
                [*] --> ListMembers : GET /teams/{team_id}
                ListMembers --> ViewMember : GET /teams/{team_id}/members/{user_id}
                ListMembers --> AddMember : POST /teams/{team_id}/
                AddMember --> ViewMember
                ViewMember --> UpdateMemberRole : PUT /teams/{team_id}/members/{user_id}
                UpdateMemberRole --> ViewMember
                ViewMember --> RemoveMember : DELETE /teams/{team_id}/members/{user_id}
                RemoveMember --> ListMembers
            }
            
            ViewTeam --> TeamMemberOperations : Manage members
        }
        
        state ProjectOperations {
            [*] --> ListProjects : GET /projects
            ListProjects --> ViewProject : GET /projects/{project_id}
            ListProjects --> CreateProject : POST /projects
            CreateProject --> ViewProject
            ViewProject --> UpdateProject : PUT /projects/{project_id}
            UpdateProject --> ViewProject
            ViewProject --> DeleteProject : DELETE /projects/{project_id}
            DeleteProject --> ListProjects
        }
        
        state MiscOperations {
            [*] --> TestOperation : GET /test
            [*] --> HealthCheck : GET /api/health
        }
    }

    state Unauthenticated {
        [*] --> LoginAttempt : POST /login
        LoginAttempt --> LoginFailed : Invalid credentials
        LoginAttempt --> Authenticated : Valid credentials
        LoginFailed --> LoginAttempt : Retry
        [*] --> HealthCheck : GET /api/health
    }
```

---
## Hypermedia implementation 

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code of the RESTful API incorporating hypermedia. The source coude should be documented using the same quality criteria in Deliverable 3. Please, remember to include original source if you have not written the code (even if you have used an AI).</li>
	<li>Necessary scripts to run your server</li>
	<li>The README.md file with all the information described in the Deliverable 3. </li>
</ol></bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

### RESTful API testing using hypermedia
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The code to test your RESTful API (Functional test)
		<ul>
			<li>The code of the test MUST be commented indicating what you are going to test in each test case.</li>
			<li>The test must include values that force error messages</li>
		</ul>
	</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to execute your tests.</li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>
Do not forget to include in the <a href="doc/README.md">README.md</a> the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.

Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.

In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.
</bloquote>

</details>

---
:pencil2: *Most important part of this section is completing the implementation. Write down here a short reflection on  the main errors you have solved thanks to the functional tests.*

---
## Justification on Hypermedia Implementation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in this section. Fill this section if your API uses hypermedia</strong>
</summary>

<bloquote>
Declare your chosen mediatype, and provide your reasoning for choosing that mediatype. For each custom link relation defined in your API's namespace, explain why it was needed (i.e. why there wasn't a suitable relation in the IANA standard). Explain how Connectedness is achieved in your API.
</bloquote>
</details>

---



The `application/json` media type was selected for our Flask web API project due to its simplicity, wide support, and alignment with RESTful API design principles. 

For our hypermedia API, JSON enabled us to embed links directly in responses (via the `_links`) without requiring HAL or JSON-LD, making it a natural fit for implementing HATEOAS principles.

---

### Custom Link Relations

We implements several custom link relations that aren't part of the IANA standard registry. These, however show  specific relationships and actions in our project:

- **update**: Update was used across almost all resources (projects, teams, tasks, users, team members) to indicate where a resource can be modified via PUT requests (perhaps we could have used edit here but update reflects it better).
  
- **delete**: Applied to all main resources to clearly signal endpoints that support DELETE operations. No IANA standard relation explicitly denotes a DELETE action.

- **members**: Used in team resources to link to the team members endpoint (e.g., `GET /teams/{id}/members`). This project-specific relation enables clients to discover and manage team membership.

- **add_member**: Indicates a POST action to add a new team member. No IANA relation exists for this specific domain action.

- **create**: Denotes POST actions to creating new resources. While IANA has "create-form" which could have been used here.

- **team**: Links from a team member back to the parent team. This custom relation aids navigation in the team membership context.

- **member**: Links to an individual team member's details or actions, clarifying relationships in the team context.

- **projects**: Used specifically after deletion to guide clients back to the projects list, providing clear post-action navigation.

---

### Connectedness

Our API achieves full connectedness through an implementation of HATEOAS principles. This makes sure that the clients can navigate the entire API without previous knowledge of its structure:

### Hypermedia Controls

Every resource response includes a `_links` object with relations like "self," "update," "delete," "collection," and domain-specific links. For example, a project response includes links to related tasks.

### Cross-Resource Navigation

The API connects related resources through meaningful links. Projects link to tasks, teams link to members, and team members link back to teams. This creates a network of connections that clients can go through without changing the URLs manually.

### Complete Resource Lifecycle

For each resource, the API provides links for the entire lifecycle - creation, retrieval, updating, and deleting. After actions like deleting, responses include links to next steps. 

### No Dead Ends

Every endpoint in our API provides navigation options to related resources or actions, ensuring there are no dead ends.

### Consistent Link Structure

Links are generated dynamically using Flask's `url_for` with `_external=True`, ensuring absolute URLs that work across environments. 

### State Transitions

The API has state transition with links. For example, a user can move from viewing a team to managing its members, updating a member's role, and adding new members, all of them guided by hypermedia links.






---

# RESTful API documentation

## API Documentation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<p>Use any of the tools presented in Exercise 3 to document the API. 

For all resources you must cover:
<ul>
<li>The possible HTTP methods exposed by this resource</li>
<li>The headers in the request and responses</li>
<li>The media type utilized (in the response Content-Type header). If you are utilizing your own media-type you must describe it in the section Own media type implementation.</li>
<li>The format of the HTTP request body (just for PUT/POST), providing a clear example. If necessary, comment the example.</li>
<li>The format of the HTTP response body, providing a clear example. If necessary, comment the example.</li>
<li>The error conditions, status code and format of the error response, providing a clear example.</li>
<li><em>If you are using an hypermedia type you must provide the profile utilized, including:</em> 
<ul>
<li>Link relations. Include methods and format of the requests if they are defined in the media type. Use as much as possible IANA defined relations.</li>
<li>Semantic descriptors. If you utilize a descriptor used in some other profile (e.g. <a href="http://schema.org/docs/schemas.html">schema.org</a>) provide the link. </li>
<li>If you are extending other profiles, do not forget to link to the extended profile.</li></ul></li>
</ul>

</bloquote>

</details>

---


:pencil2: <em>Put the link to your API documentation here</em>
---
You can access the API documentation via this link:

```bash
http://localhost:5000/apidocs/
```

## Use of AI

---

:pencil: After writing the response codes for one route, we used Claude AI to replicate these codes for the remaining routes.

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Swagger documentation (users, authentication, teams, projects, tasks and category.)|Muhammad Hassan Sohail|4 hours| 
|Reviewed and Tested all the documentation + Swagger documentation (team members) + State Machine Diagram |Uswah Batool|4 hours| 
|Implemented the Hypermedias and Worked on the Hypermedia Design |Syed Abdullah Hassan|5 hours| 
|Hypermedia Design | Matheo Morin |5 hours| 
