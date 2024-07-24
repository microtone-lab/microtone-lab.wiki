Backend:
- Java (Spring)
- Spring JPA
- JUnit
- Mockito

Deployment
- Kubernetes (EKS)
- IaC with Terraform
- Logging with Splunk? Or CloudWatch

Database:
- MySQL

Frontend:
- React
- Web Audio API
- Bootstrap
- Bundler: Webpack
- Font Awesome
- Testing: Playwright
- Unit Testing: TBD

CI/CD:
- Trunk based development
- Code reviews gate pull request merges
- CI/CD pipeline gates pull request merges
- GitHub actions? Travis CI? Circle CI?

Features:
- In-browser microtonal sequencer
- User account creation, with ownership of sequences
- "Like"ing other user's sequences
- View a user's "Like"d sequences
- Track views on a sequence
- Sequence viewer: Sort by new, likes, views
- Sequence viewer: Filter by tuning system
- Sequence viewer: Pagination of result set

Users own:
- Sequences
- Likes


Application components:
- Sequencer
- Users and authorization
- Sequence viewer


Pages:
- Sequence viewer
- Sequence:
- - Read-only mode
- - Edit mode (only for owner)
- User Registration
- - OAuth login through Google?
- User Login
- User 
- - Read-only mode
- - Edit mode