# 📋 SNIGZ'S ARENA - QUICK REFERENCE GUIDE

**Quick access to essential information**

---

## 🚀 QUICK START (5 Minutes)

### Prerequisites
```bash
java -version    # 17+
mvn -version     # 3.8+
```

### Run Application
```bash
git clone https://github.com/snigzmotivation/portfolio-service.git
cd portfolio-service
mvn clean spring-boot:run
```

### Access
- Frontend: http://localhost:8080
- API: http://localhost:8080/api/portfolio

---

## 🏗️ ARCHITECTURE AT A GLANCE

```
Browser → CDN/LB → Spring Boot (8080)
                   ├── Frontend (HTML/CSS/JS)
                   └── API (/api/portfolio)
                   
External:
Message Service (8081) ← Contact Form
```

---

## 🎨 DESIGN COLORS

| Name | Hex | Usage |
|------|-----|-------|
| Ink | #14213d | Main Text |
| Aqua | #20a39e | Buttons |
| Paper | #f7f4ee | Background |
| Muted | #556070 | Secondary Text |

---

## 📱 RESPONSIVE BREAKPOINTS

```
Desktop: ≥1025px (3 columns)
Tablet:  651-1024px (2 columns)
Mobile:  ≤650px (1 column)
```

---

## 🔌 API ENDPOINTS

### GET /api/portfolio
```bash
curl http://localhost:8080/api/portfolio

Returns:
{
  "name": "Snigzmotivation&Vlogs",
  "tagline": "Stay Motivated...",
  "about": "Welcome to...",
  "content": [...]
}
```

### POST /api/messages
```bash
curl -X POST http://localhost:8081/api/messages \
  -H "Content-Type: application/json" \
  -d '{"name":"John","email":"john@example.com","message":"Hi!"}'

Returns: {"status":"success"}
```

---

## 📁 PROJECT STRUCTURE

```
src/main/
├── java/com/snigzmotivation/portfolio/
│   ├── PortfolioServiceApplication.java
│   ├── controller/PortfolioController.java
│   ├── config/WebConfig.java
│   └── ...
└── resources/
    ├── application.properties
    └── static/
        ├── index.html
        ├── app.js
        ├── style.css
        └── img/
```

---

## 🐳 DOCKER QUICK COMMANDS

```bash
# Build
mvn clean package
docker build -t portfolio-service:1.0 .

# Run Single
docker run -p 8080:8080 portfolio-service:1.0

# Run Multiple Services
docker-compose up -d
docker-compose logs -f
docker-compose down
```

---

## 🔧 COMMON MAVEN COMMANDS

```bash
mvn clean package       # Build JAR
mvn spring-boot:run     # Run application
mvn test               # Run tests
mvn clean              # Clean build
mvn compile            # Compile only
mvn dependency:tree    # View dependencies
```

---

## 🐛 TROUBLESHOOTING QUICK FIXES

| Issue | Fix |
|-------|-----|
| Port 8080 in use | `mvn spring-boot:run -Dspring-boot.run.arguments="--server.port=8081"` |
| Message service error | Start port 8081 service |
| CORS error | Check @CrossOrigin in WebConfig |
| Assets not loading | Verify src/main/resources/static/ |
| Build fails | `mvn clean compile` |

---

## 📊 KEY PERFORMANCE METRICS

| Metric | Target |
|--------|--------|
| Page Load | < 2s |
| API Response | < 200ms |
| Mobile Score | 85+ |
| Desktop Score | 90+ |
| Uptime | 99.9% |

---

## 📱 FRONTEND SECTIONS

1. **Hero** - Profile, title, tagline, button
2. **About** - Channel description
3. **Featured** - 3 content cards
4. **Founder** - Bio information
5. **Contact** - Form + modal
6. **Footer** - Copyright

---

## 🔐 SECURITY FEATURES

✅ CORS enabled  
✅ Input validated  
✅ Semantic HTML  
✅ WCAG compliant  
✅ Responsive design  

---

## 📈 DEVELOPMENT PHASES

| Phase | Timeline | Status |
|-------|----------|--------|
| MVP | Current | ✅ Complete |
| Database | 1-2 months | ⏳ Planned |
| Auth | 2-3 months | ⏳ Planned |
| CMS | 3-4 months | ⏳ Planned |
| Analytics | 4-6 months | ⏳ Planned |

---

## 🎯 KEY FILES

| File | Purpose |
|------|---------|
| pom.xml | Maven dependencies |
| application.properties | App config |
| WebConfig.java | CORS setup |
| PortfolioController.java | API endpoints |
| index.html | Main page |
| app.js | Frontend logic |
| style.css | Styling |

---

## 📞 SUPPORT

**GitHub:** https://github.com/snigzmotivation/portfolio-service  
**Email:** dev-support@snigzmotivation.com  

---

## ⚡ PERFORMANCE TIPS

**Frontend:**
- Lazy load images
- Minify CSS/JS
- Use browser caching

**Backend:**
- Cache responses
- Index databases
- Pool connections

---

## 🔄 DATA FLOWS

**Page Load:**
Browser → Spring Boot → index.html → fetch /api/portfolio → DOM update

**Contact Form:**
Form → Validation → POST /api/messages → External Service → Response

**Modal:**
Click "Contact Us" → showModal() → Dialog opens → User interacts

---

## 📝 TECHNOLOGY STACK

- **Frontend:** HTML5, CSS3, ES6+ JavaScript
- **Backend:** Spring Boot 3.3.2, Java 17
- **Database:** PostgreSQL (Future)
- **Cache:** Redis (Future)
- **DevOps:** Docker, Docker Compose
- **Build:** Maven
- **Server:** Apache Tomcat 10.1.x

---

## ✨ NEXT STEPS

1. Read full documentation: `ARCHITECTURE_DESIGN_COMPLETE.md`
2. Follow Quick Start Guide
3. Clone repository
4. Run locally with `mvn spring-boot:run`
5. Explore code structure
6. Deploy with Docker

---

**Last Updated:** October 10, 2026  
**Version:** 1.0

---

For detailed documentation, see: **ARCHITECTURE_DESIGN_COMPLETE.md**
