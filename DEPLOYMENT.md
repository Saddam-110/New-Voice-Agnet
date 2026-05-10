# Deployment Guide

## Local Development

### Prerequisites
- Node.js 18+
- npm or yarn
- OpenAI API Key
- Twilio Account (optional for production)

### Setup

```bash
# 1. Clone repository
git clone https://github.com/Saddam-110/New-Voice-Agnet.git
cd New-Voice-Agnet

# 2. Install dependencies
npm install

# 3. Configure environment
cp .env.example .env

# 4. Update .env with your API keys
# - OPENAI_API_KEY=your_key
# - TWILIO_ACCOUNT_SID=your_sid
# - TWILIO_AUTH_TOKEN=your_token

# 5. Start development server
npm run dev
```

Access dashboard at: http://localhost:3000/dashboard

---

## Docker Deployment

### Using Docker

```bash
# Build image
docker build -t isp-voice-agent .

# Run container
docker run -p 3000:3000 \
  -e OPENAI_API_KEY=your_key \
  -e TWILIO_ACCOUNT_SID=your_sid \
  -e TWILIO_AUTH_TOKEN=your_token \
  isp-voice-agent
```

### Using Docker Compose

```bash
# Create .env file with all required variables
cp .env.example .env

# Start services
docker-compose up -d

# View logs
docker-compose logs -f isp-voice-agent

# Stop services
docker-compose down
```

---

## Cloud Deployment

### Heroku

```bash
# 1. Install Heroku CLI
# https://devcenter.heroku.com/articles/heroku-cli

# 2. Login to Heroku
heroku login

# 3. Create app
heroku create isp-voice-agent

# 4. Set environment variables
heroku config:set OPENAI_API_KEY=your_key
heroku config:set TWILIO_ACCOUNT_SID=your_sid
heroku config:set TWILIO_AUTH_TOKEN=your_token

# 5. Deploy
git push heroku main

# 6. View logs
heroku logs --tail
```

App URL: https://isp-voice-agent.herokuapp.com

### AWS (Lambda + API Gateway)

```bash
# 1. Install AWS CLI
# https://aws.amazon.com/cli/

# 2. Configure credentials
aws configure

# 3. Deploy using SAM
sam build
sam deploy --guided

# 4. Get endpoint
aws cloudformation describe-stacks --stack-name isp-voice-agent
```

### Google Cloud Run

```bash
# 1. Install Google Cloud CLI
# https://cloud.google.com/sdk/docs/install

# 2. Authenticate
gcloud auth login

# 3. Deploy
gcloud run deploy isp-voice-agent \
  --source . \
  --platform managed \
  --region us-central1 \
  --set-env-vars OPENAI_API_KEY=your_key

# 4. Get service URL
gcloud run services describe isp-voice-agent --region us-central1
```

### DigitalOcean App Platform

```bash
# 1. Create app.yaml
cat > app.yaml << EOF
name: isp-voice-agent
services:
- name: api
  http_routes:
  - path: /
  source_dir: .
  build_command: npm install
  run_command: npm start
  envs:
  - key: OPENAI_API_KEY
    value: your_key
  - key: TWILIO_ACCOUNT_SID
    value: your_sid
EOF

# 2. Deploy via UI or CLI
# https://docs.digitalocean.com/products/app-platform/
```

---

## Environment Variables

Required for production:

```env
NODE_ENV=production
PORT=3000

# OpenAI
OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-4

# Twilio (for voice)
TWILIO_ACCOUNT_SID=ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TWILIO_AUTH_TOKEN=your_token
TWILIO_PHONE_NUMBER=+1234567890

# ISP API
ISP_API_KEY=your_key
ISP_DB_URL=your_database_url
```

---

## Monitoring

### Health Check

```bash
curl http://localhost:3000/health
```

Response:
```json
{
  "status": "online",
  "timestamp": "2026-05-10T21:00:00.000Z",
  "version": "1.0.0"
}
```

### Logs

```bash
# Development
npm run dev

# Docker
docker-compose logs -f

# Heroku
heroku logs --tail

# Google Cloud
gcloud run logs read isp-voice-agent --limit 50
```

### Metrics

Access dashboard at: `/dashboard`

Tracks:
- Active calls
- Average resolution time
- Escalation rate
- Customer satisfaction
- Call duration trends

---

## Scaling

### Horizontal Scaling

For high-volume deployments:

1. **Database**: Use PostgreSQL or MongoDB
2. **Message Queue**: Implement Redis for call queuing
3. **Load Balancer**: Use Nginx or AWS ALB
4. **Caching**: Add Redis for frequently accessed data
5. **CDN**: Serve static assets via CloudFlare

### Performance Tips

- Enable gzip compression
- Cache API responses (5-60 seconds)
- Use connection pooling for database
- Implement rate limiting
- Monitor memory usage

---

## Troubleshooting

### Container won't start
```bash
docker logs <container_id>
docker run -it isp-voice-agent /bin/sh
```

### API errors
- Check `.env` file is properly configured
- Verify API keys are valid
- Check network connectivity
- Review server logs: `docker-compose logs`

### High memory usage
```bash
# Check memory
docker stats

# Increase container memory
docker run -m 2g isp-voice-agent
```

### Port already in use
```bash
# Change port in .env
PORT=3001

# Or free existing port
lsof -i :3000
kill -9 <PID>
```

---

## Production Checklist

- [ ] Set `NODE_ENV=production`
- [ ] Enable HTTPS/SSL
- [ ] Configure rate limiting
- [ ] Set up monitoring and alerts
- [ ] Implement logging system
- [ ] Configure backup strategy
- [ ] Security audit completed
- [ ] Load testing passed
- [ ] Disaster recovery plan
- [ ] Documentation complete

---

## Support

For deployment issues, open an issue on GitHub:
https://github.com/Saddam-110/New-Voice-Agnet/issues
