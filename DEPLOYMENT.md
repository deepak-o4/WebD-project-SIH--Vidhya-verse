# EduHub - Live Server Deployment Guide

## 🚀 Multiple Deployment Options

### Option 1: Docker Deployment (Recommended)

#### Prerequisites
- Docker and Docker Compose installed
- 4GB+ RAM available

#### Quick Start
```bash
# Run the automated deployment script
./deploy.sh
```

Or manually:
```bash
# Build and start all services
docker-compose up --build -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

**Access URLs:**
- Frontend: http://localhost:3000
- Backend API: http://localhost:5000
- MongoDB: localhost:27017

---

### Option 2: Heroku Deployment

#### Prerequisites
- Heroku CLI installed
- Git repository initialized

#### Steps
1. **Create Heroku App:**
```bash
heroku create your-eduhub-app
```

2. **Set Environment Variables:**
```bash
heroku config:set NODE_ENV=production
heroku config:set MONGODB_URI=your-mongodb-atlas-uri
heroku config:set JWT_SECRET=your-secure-jwt-secret
heroku config:set OPENAI_API_KEY=your-openai-key
```

3. **Deploy:**
```bash
git add .
git commit -m "Deploy to Heroku"
git push heroku main
```

4. **View App:**
```bash
heroku open
```

---

### Option 3: Railway Deployment

#### Steps
1. Visit [Railway.app](https://railway.app)
2. Connect your GitHub repository
3. Add environment variables:
   - `MONGODB_URI`
   - `JWT_SECRET`
   - `OPENAI_API_KEY`
   - `NODE_ENV=production`
4. Deploy automatically

---

### Option 4: Render Deployment

#### Steps
1. Visit [Render.com](https://render.com)
2. Create new Web Service
3. Connect your repository
4. Configure:
   - Build Command: `npm install`
   - Start Command: `npm start`
5. Add environment variables
6. Deploy

---

### Option 5: DigitalOcean App Platform

#### Steps
1. Visit DigitalOcean App Platform
2. Create new app from GitHub
3. Configure build settings:
   - Build Command: `npm install && npm run build`
   - Run Command: `npm start`
4. Add environment variables
5. Deploy

---

## 🔧 Environment Variables Required

```env
NODE_ENV=production
PORT=5000
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/eduhub
JWT_SECRET=your-super-secure-secret-key
OPENAI_API_KEY=your-openai-api-key
CORS_ORIGIN=https://your-frontend-domain.com
```

## 📦 Database Setup

### MongoDB Atlas (Recommended for Production)
1. Create account at [MongoDB Atlas](https://www.mongodb.com/atlas)
2. Create new cluster
3. Get connection string
4. Add to `MONGODB_URI` environment variable

### Local MongoDB (Development)
```bash
# Install MongoDB
brew install mongodb-community

# Start MongoDB
brew services start mongodb-community

# Use connection string: mongodb://localhost:27017/eduhub
```

## 🔐 Security Checklist

- [ ] Set strong JWT_SECRET
- [ ] Configure CORS for production domain
- [ ] Use HTTPS in production
- [ ] Set up MongoDB authentication
- [ ] Enable rate limiting
- [ ] Add input validation
- [ ] Set up logging and monitoring

## 📊 Monitoring & Logs

### View Application Logs
```bash
# Docker
docker-compose logs -f backend

# Heroku
heroku logs --tail

# Railway/Render - Check dashboard
```

## 🛠 Troubleshooting

### Common Issues

1. **MongoDB Connection Failed**
   - Check MONGODB_URI format
   - Verify network access in MongoDB Atlas
   - Ensure credentials are correct

2. **CORS Errors**
   - Add frontend domain to CORS_ORIGIN
   - Check browser console for specific errors

3. **Build Failures**
   - Ensure all dependencies are in package.json
   - Check Node.js version compatibility
   - Verify environment variables are set

4. **Port Already in Use**
   ```bash
   # Find process using port
   lsof -i :5000
   
   # Kill process
   kill -9 <PID>
   ```

## 📈 Performance Optimization

1. **Enable Gzip Compression**
2. **Use CDN for Static Assets**
3. **Implement Caching**
4. **Database Indexing**
5. **Load Balancing**

## 🔄 CI/CD Pipeline

GitHub Actions workflow is included in `.github/workflows/deploy.yml`

## 🆘 Support

If you encounter issues:
1. Check logs for error messages
2. Verify environment variables
3. Test database connectivity
4. Check network/firewall settings