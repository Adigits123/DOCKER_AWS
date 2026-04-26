# Docker AWS Collaborative Editor

A full-stack collaborative code editor built with React, Node.js, and Socket.IO, containerized with Docker and deployed on AWS.

## Features

- **Real-time Collaboration**: Multiple users can edit code simultaneously using Yjs and Socket.IO
- **Monaco Editor**: Powered by the same editor as VS Code
- **Modern UI**: Built with React and styled with Tailwind CSS
- **Containerized**: Docker multi-stage build for efficient deployment
- **AWS Deployment**: Hosted on AWS with load balancer

## Tech Stack

### Frontend
- React 19
- Vite
- Tailwind CSS
- Monaco Editor
- Yjs for CRDTs
- Socket.IO client

### Backend
- Node.js with Express
- Socket.IO server
- Y-Socket.IO for real-time collaboration

### Infrastructure
- Docker (multi-stage build)
- AWS ECR for container registry
- AWS ALB for load balancing

## Project Structure

```
.
├── dockerfile              # Multi-stage Docker build
├── backend/                # Node.js Express server
│   ├── package.json
│   ├── server.js
│   └── public/            # Served static files (built frontend)
├── frontend/               # React application
│   ├── package.json
│   ├── vite.config.js
│   ├── src/
│   │   ├── main.jsx
│   │   └── app/
│   │       ├── App.jsx
│   │       └── App.css
│   └── public/
└── README.md
```

## Local Development

### Prerequisites
- Node.js 20+
- Docker
- AWS CLI (for deployment)

### Running Locally

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd DOCKER_AWS
   ```

2. **Start the backend**
   ```bash
   cd backend
   npm install
   npm run dev
   ```

3. **Start the frontend** (in a new terminal)
   ```bash
   cd frontend
   npm install
   npm run dev
   ```

4. **Build and run with Docker**
   ```bash
   docker build -f dockerfile -t docker-aws .
   docker run -p 3000:3000 docker-aws
   ```

## Deployment

The application is deployed on AWS using:

- **Amazon ECR**: Container registry
- **Application Load Balancer**: Load balancing and routing

### Deploy to AWS

1. **Build and push Docker image**
   ```bash
   # Authenticate with ECR
   aws ecr get-login-password --region ap-northeast-1 | docker login --username AWS --password-stdin 468724946594.dkr.ecr.ap-northeast-1.amazonaws.com

   # Build and tag
   docker build -f dockerfile -t docker-aws .
   docker tag docker-aws:latest 468724946594.dkr.ecr.ap-northeast-1.amazonaws.com/docker-aws/server:latest

   # Push to ECR
   docker push 468724946594.dkr.ecr.ap-northeast-1.amazonaws.com/docker-aws/server:latest
   ```

2. **Update ECS service** (or equivalent deployment method)

## Live Demo

Access the live application at:
http://docker-aws-yt-ALB-1992996784.ap-northeast-1.elb.amazonaws.com

## Scripts

### Backend
- `npm run dev`: Start development server with nodemon
- `npm start`: Start production server

### Frontend
- `npm run dev`: Start Vite development server
- `npm run build`: Build for production
- `npm run preview`: Preview production build
- `npm run lint`: Run ESLint

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test locally
5. Submit a pull request

## License

ISC