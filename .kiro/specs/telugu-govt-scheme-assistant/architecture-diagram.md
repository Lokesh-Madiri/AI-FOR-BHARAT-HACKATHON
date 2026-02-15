# GovtDoc AI+ AWS Architecture Diagram

## System Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          GovtDoc AI+ System Architecture                     │
└─────────────────────────────────────────────────────────────────────────────┘

┌──────────────┐
│  AP Citizens │
│  (5K Vizag)  │
└──────┬───────┘
       │
       │ Upload Aadhaar/Certs
       │ Receive Notifications
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                            FRONTEND LAYER                                     │
│  ┌────────────────────────────────────────────────────────────────────┐     │
│  │  React PWA (Progressive Web App)                                    │     │
│  │  - Document Upload Interface                                        │     │
│  │  - Scheme Eligibility Dashboard                                     │     │
│  │  - Form Preview & Download                                          │     │
│  │  - Telugu Voice Guide Player                                        │     │
│  └────────────────────────────────────────────────────────────────────┘     │
└──────────────────────────────────┬───────────────────────────────────────────┘
                                   │
                                   │ HTTPS/REST API
                                   ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                          API GATEWAY LAYER                                    │
│  ┌────────────────────────────────────────────────────────────────────┐     │
│  │  AWS API Gateway / FastAPI Routes                                  │     │
│  │  - /upload-document                                                 │     │
│  │  - /check-eligibility                                               │     │
│  │  - /generate-form                                                   │     │
│  │  - /get-schemes                                                     │     │
│  └────────────────────────────────────────────────────────────────────┘     │
└──────────────────────────────────┬───────────────────────────────────────────┘
                                   │
                    ┌──────────────┼──────────────┐
                    │              │              │
                    ▼              ▼              ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                         BACKEND SERVICES LAYER                                │
│                                                                               │
│  ┌─────────────────┐  ┌─────────────────┐  ┌──────────────────┐            │
│  │  FastAPI Server │  │ Scrapy Scraper  │  │  Tesseract OCR   │            │
│  │                 │  │                 │  │                  │            │
│  │ • Smart Match   │  │ • Daily 3AM Job │  │ • Extract Aadhaar│            │
│  │ • Rule Engine   │  │ • Scrape Portals│  │ • Parse Certs    │            │
│  │ • Eligibility   │  │ • Update Schemes│  │ • Data Validation│            │
│  │ • Notifications │  │ • 50 Schemes    │  │                  │            │
│  └────────┬────────┘  └────────┬────────┘  └────────┬─────────┘            │
│           │                    │                     │                       │
│  ┌────────┴────────┐  ┌────────┴────────┐                                   │
│  │ PDF Generator   │  │ Telugu Voice    │                                   │
│  │                 │  │ Guide Generator │                                   │
│  │ • Meeseva Forms │  │                 │                                   │
│  │ • Auto-fill Data│  │ • Instructions  │                                   │
│  └─────────────────┘  └─────────────────┘                                   │
└──────────────────────────────────┬───────────────────────────────────────────┘
                                   │
                    ┌──────────────┼──────────────┐
                    │              │              │
                    ▼              ▼              ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                           DATA LAYER                                          │
│                                                                               │
│  ┌─────────────────────────────────────┐  ┌──────────────────────────────┐  │
│  │  SQLite Database                    │  │  AWS S3 / Local Storage      │  │
│  │                                     │  │                              │  │
│  │  Tables:                            │  │  • Uploaded Documents        │  │
│  │  • schemes (50 AP schemes)          │  │  • Generated PDFs            │  │
│  │  • citizens (user profiles)         │  │  • Voice Guide Audio         │  │
│  │  • applications (tracking)          │  │  • OCR Processed Images      │  │
│  │  • eligibility_rules                │  │                              │  │
│  │  • notifications_log                │  │                              │  │
│  └─────────────────────────────────────┘  └──────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────────────┘
                    ▲
                    │
                    │ Scrape Daily
                    │
┌──────────────────────────────────────────────────────────────────────────────┐
│                      EXTERNAL DATA SOURCES                                    │
│                                                                               │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐          │
│  │ sspensions.      │  │ meeseva.         │  │ jnanabhumi.      │          │
│  │ ap.gov.in        │  │ ap.gov.in        │  │ ap.gov.in        │          │
│  │                  │  │                  │  │                  │          │
│  │ • NTR Bharosa    │  │ • Application    │  │ • Jagananna      │          │
│  │ • Apathbandhu    │  │   Status         │  │   Vidya          │          │
│  │ • Pension Data   │  │ • Requirements   │  │ • Student Fees   │          │
│  └──────────────────┘  └──────────────────┘  └──────────────────┘          │
└──────────────────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────────────────┐
│                      NOTIFICATION SERVICES                                    │
│                                                                               │
│  ┌─────────────────────────────────┐  ┌──────────────────────────────────┐  │
│  │  WhatsApp Business API          │  │  SMS Gateway (Twilio/AWS SNS)    │  │
│  │                                 │  │                                  │  │
│  │  "🚜 Rythu ₹13K! Cert పంపండి"  │  │  Targeted alerts to citizens     │  │
│  └─────────────────────────────────┘  └──────────────────────────────────┘  │
│                    │                              │                          │
│                    └──────────────┬───────────────┘                          │
│                                   ▼                                           │
│                          ┌─────────────────┐                                 │
│                          │  AP Citizens    │                                 │
│                          │  (Mobile Phones)│                                 │
│                          └─────────────────┘                                 │
└──────────────────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────────────────┐
│                    MONITORING & DEPLOYMENT                                    │
│                                                                               │
│  ┌─────────────────────┐  ┌─────────────────────┐  ┌──────────────────┐    │
│  │ AWS CloudWatch      │  │ Railway Platform    │  │ GitHub Actions   │    │
│  │ • Logs              │  │ • Auto Deploy       │  │ • CI/CD Pipeline │    │
│  │ • Metrics           │  │ • Scaling           │  │ • Testing        │    │
│  │ • Alerts            │  │ • Environment Vars  │  │                  │    │
│  └─────────────────────┘  └─────────────────────┘  └──────────────────┘    │
└──────────────────────────────────────────────────────────────────────────────┘
```

## Key Data Flows

### 1. Daily Scheme Update Flow (3 AM)
```
Scrapy Scheduler → AP Govt Portals → Parse HTML → 
Extract Scheme Data → Update SQLite → Log Changes
```

### 2. Citizen Eligibility Check Flow
```
User Profile → Rule Engine (age≥65 OR farmer_cert=yes) → 
Match Schemes → Generate Notification → WhatsApp/SMS
```

### 3. Document Upload & Form Generation Flow
```
Upload Aadhaar/Cert → Tesseract OCR → Extract Data → 
Validate → Auto-fill Meeseva Form → Generate PDF → 
Telugu Voice Guide → Download Package
```

### 4. Smart Matching Rules
```sql
-- Example: NTR Bharosa Pension
IF age >= 65 AND state = 'AP' THEN eligible

-- Example: Rythu Bharosa
IF farmer_certificate = 'yes' AND land_ownership = 'yes' THEN eligible

-- Example: Jagananna Vidya
IF student = 'yes' AND income < 250000 THEN eligible
```

## Technology Stack

### Frontend
- React 18 with PWA capabilities
- GSAP for animations
- Tailwind CSS for styling
- Service Workers for offline support

### Backend
- FastAPI (Python 3.10+)
- Scrapy for web scraping
- Tesseract OCR for document processing
- ReportLab/PyPDF2 for PDF generation
- gTTS for Telugu voice synthesis

### Database
- SQLite (development/pilot)
- PostgreSQL (production scale)

### Infrastructure
- Railway for deployment
- AWS S3 for document storage (optional)
- WhatsApp Business API
- SMS Gateway (Twilio/AWS SNS)

### Monitoring
- AWS CloudWatch
- Sentry for error tracking
- Custom analytics dashboard

## Deployment Architecture

```
GitHub Repository
       ↓
GitHub Actions (CI/CD)
       ↓
Railway Platform
       ↓
Production Environment
  - FastAPI Server (2 instances)
  - Scrapy Scheduler (cron job)
  - SQLite/PostgreSQL
  - S3 Storage
       ↓
5K Vizag Citizens → 1M AP Citizens (Scale)
```

## Security Considerations

1. **Data Privacy**: Aadhaar data encrypted at rest and in transit
2. **Authentication**: JWT tokens for API access
3. **Rate Limiting**: Prevent scraping abuse
4. **Input Validation**: Sanitize all user inputs
5. **HTTPS Only**: All communications encrypted

## Performance Targets

- API Response Time: < 500ms
- OCR Processing: < 3 seconds per document
- PDF Generation: < 2 seconds
- Daily Scrape: Complete in < 30 minutes
- Notification Delivery: < 5 seconds
- Support: 5K concurrent users (pilot), 1M users (scale)

## Cost Estimate (Pilot - 5K Users)

- Railway Hosting: $20/month
- WhatsApp Business API: $50/month
- SMS Gateway: $30/month
- S3 Storage: $10/month
- **Total: ~$110/month**

## Scalability Path

1. **Week 1**: 5K Vizag citizens (pilot)
2. **Month 3**: 50K district-wide
3. **Year 1**: 1M AP citizens
4. **Migration**: SQLite → PostgreSQL, Railway → AWS ECS
