# K-Live Architecture Documentation

## Overview
K-Live is a comprehensive platform designed to manage live streaming services with a robust architecture and a scalable tech stack.

## Tech Stack
- **Frontend:** React.js, Redux, WebSocket API
- **Backend:** Node.js, Express.js
- **Database:** PostgreSQL
- **Real-Time Features:** Socket.IO, Redis Pub/Sub
- **Video Processing:** FFmpeg, AWS Media Services
- **Deployment:** Docker, Kubernetes, AWS

## Database Schema
### SQL Tables
1. **Users**
   - id (serial, primary key)
   - username (varchar, unique)
   - password (varchar)
   - email (varchar, unique)
   - created_at (timestamp)

2. **Streams**
   - id (serial, primary key)
   - user_id (integer, foreign key references Users(id))
   - title (varchar)
   - description (text)
   - status (enum ["live", "offline"])
   - created_at (timestamp)

3. **Messages**
   - id (serial, primary key)
   - stream_id (integer, foreign key references Streams(id))
   - user_id (integer, foreign key references Users(id))
   - content (text)
   - created_at (timestamp)

4. **Viewers**
   - id (serial, primary key)
   - stream_id (integer, foreign key references Streams(id))
   - user_id (integer, foreign key references Users(id))
   - joined_at (timestamp)

## RESTful API Design
### Endpoints
1. **User Authentication**
   - POST /api/auth/register
   - POST /api/auth/login

2. **Streams Management**
   - POST /api/streams/create
   - GET /api/streams/:id
   - PUT /api/streams/:id/update
   - DELETE /api/streams/:id/delete

3. **Messaging**
   - POST /api/streams/:id/messages
   - GET /api/streams/:id/messages

4. **Viewership**
   - POST /api/streams/:id/viewers
   - GET /api/streams/:id/viewers

## WebSocket Events
- **onMessage:** When a new message is sent in a stream.
- **onJoin:** When a user joins a stream.
- **onLeave:** When a user leaves a stream.
- **onUpdate:** When a stream's information is updated.

## Component Architecture
### Frontend
- **Components:**
  - StreamList
  - StreamPlayer
  - ChatBox
  - UserProfile

### Backend
- **Services:**
  - UserService
  - StreamService
  - MessageService
- **Controllers:**
  - AuthController
  - StreamController
  - MessageController

## Real-Time Features Pipeline
- **WebSocket Connection** to handle live updates.
- **Redis Pub/Sub** to manage event distribution.
- **Message consumer** to process incoming messages and push them to clients.

## Video Processing Workflow
1. **Streaming Input**: Ingest video using RTMP.
2. **Processing**: Use FFmpeg for video encoding and transcoding.
3. **Storage**: Temporarily store stream on AWS S3.
4. **Serving**: Deliver live stream using AWS CloudFront.

## 5-Phase Implementation Roadmap
1. **Phase 1 - Requirements Gathering**: Define the project scope and user stories.
2. **Phase 2 - Design Architecture**: Create detailed tech and component architecture plans.
3. **Phase 3 - Development**: Implement frontend and backend services iteratively.
4. **Phase 4 - Testing**: Conduct unit and integration tests for all components.
5. **Phase 5 - Deployment**: Use Docker and Kubernetes for scalable deployment.

## Deployment Strategy
- Use AWS EKS for Kubernetes management.
- Implement CI/CD using GitHub Actions.
- Monitor application with AWS CloudWatch.