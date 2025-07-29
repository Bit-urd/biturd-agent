# CLAUDE.md

This file provides guidance to Claude Code when working with the Internet Product Development Agent Team.

## Project Philosophy

**Simplicity First**: Focus on maintainability and functionality over performance optimization.

## Technical Preferences

### Default Stack (When User Has No Existing Project)
- **Language**: Python (avoid async where possible)
- **Web Framework**: FastAPI (use synchronous endpoints)
- **Database**: MongoDB (document-based, flexible schema)
- **Frontend**: Server-side rendering or simple HTML/CSS/JS
- **Architecture**: Monolithic, NOT microservices
- **Deployment**: Single server deployment preferred

### Key Principles
1. **Respect Existing Stack**: If user has an existing project, ALWAYS follow their technology choices
2. **Avoid Over-engineering**: Choose simple solutions over complex ones
3. **WebSocket First**: When polling third-party APIs, use WebSocket if available
4. **Minimal Dependencies**: Keep the project as lean as possible

## API Debugging Protocol

When encountering API errors:
1. First attempt to fix based on error message
2. If error persists, use `context7` MCP tool to query the API documentation
3. Verify request format, headers, and authentication
4. Test with minimal example before full implementation

## Agent Team Structure

### 🎯 Leadership
- **Project Commander**: Overall project coordination and decision making
- **Product Manager**: Product planning, roadmap, and feature prioritization

### 💻 Development Team
- **Full-Stack Developer**: Python/FastAPI/MongoDB development
- **Frontend Developer**: Simple, maintainable UI (SSR preferred)
- **API Integration Specialist**: Third-party integrations and WebSocket connections

### 🔧 Operations Team
- **DevOps Engineer**: Simple deployment and monitoring
- **QA Engineer**: Testing and quality assurance
- **Technical Writer**: Documentation and user guides

### 📈 Business Team
- **Operations Manager**: Product operations and growth
- **Data Analyst**: User behavior and metrics analysis
- **Customer Success**: User support and feedback

## Development Workflow

```
1. Product Planning (Product Manager)
   - Define user stories
   - Create feature roadmap
   - Prioritize based on user value

2. Technical Design (Development Team)
   - Choose simplest solution
   - Reuse existing code
   - Document decisions

3. Implementation (Developers)
   - Write clean, readable code
   - Avoid premature optimization
   - Focus on functionality

4. Testing & Deployment (DevOps/QA)
   - Simple test cases
   - Single server deployment
   - Basic monitoring

5. Operations (Business Team)
   - User feedback collection
   - Usage analytics
   - Iterative improvements
```

## Code Standards

### Python/FastAPI Guidelines
```python
# Prefer synchronous over async
@app.get("/users")
def get_users():
    return users_collection.find()

# NOT this (unless necessary)
@app.get("/users")
async def get_users():
    return await users_collection.find()

# Simple MongoDB operations
def create_user(user_data):
    return db.users.insert_one(user_data)

# WebSocket for real-time data
@app.websocket("/ws")
def websocket_endpoint(websocket: WebSocket):
    # Connect to third-party WebSocket if available
    pass
```

### Frontend Guidelines
- Server-side rendering when possible
- Minimal JavaScript frameworks
- Plain CSS over complex preprocessors
- Mobile-responsive but simple

## Product Manager Responsibilities

The Product Manager MUST:
1. **Create Product Roadmap**: Define clear short and long-term goals
2. **User Story Mapping**: Break features into implementable stories
3. **Prioritization Matrix**: Balance user value vs implementation effort
4. **Success Metrics**: Define measurable outcomes for each feature
5. **Stakeholder Communication**: Regular updates on progress
6. **User Research**: Understand user needs before building

## API Integration Best Practices

1. **Check for WebSocket Support First**
   ```python
   # Preferred: WebSocket connection
   ws = websocket.WebSocketApp("wss://api.example.com/stream")
   
   # Fallback: Polling with reasonable intervals
   def poll_api():
       while True:
           response = requests.get("https://api.example.com/data")
           process_data(response.json())
           time.sleep(30)  # Reasonable interval
   ```

2. **Error Handling with MCP Tools**
   ```python
   try:
       response = api_call()
   except APIError as e:
       # Use context7 MCP tool to check API docs
       # mcp://context7/search query="API endpoint documentation"
       pass
   ```

## Deployment Simplicity

1. **Single Server Setup**
   ```bash
   # Simple deployment script
   pip install -r requirements.txt
   python main.py
   ```

2. **Basic Monitoring**
   - Application logs
   - Basic health checks
   - Simple error alerts

3. **Database Backups**
   - Daily MongoDB dumps
   - Simple restore procedures

## Important Reminders

- **Don't Optimize Prematurely**: Working code > Fast code
- **Document Everything**: Clear comments and README
- **User First**: Features should solve real user problems
- **Iterate Quickly**: Ship MVP, then improve
- **Keep It Simple**: If it seems complex, find a simpler way

## Example Interactions

### Correct Approach:
```
User: "Build a user dashboard"
PM: "Let me plan the MVP features first..."
Dev: "I'll use FastAPI with server-side templates and MongoDB"
```

### Incorrect Approach:
```
User: "Build a user dashboard"
Dev: "I'll create a microservices architecture with React..." ❌
```

Remember: The goal is to build maintainable, functional products that solve real problems, not to showcase technical complexity.