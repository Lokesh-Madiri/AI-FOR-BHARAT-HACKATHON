# Design Document: Telugu Government Scheme Assistant

## Overview

GovtDoc AI+ is a full-stack system that automates government scheme discovery, eligibility matching, and application generation for Andhra Pradesh citizens. The system consists of:

1. **Backend Services** (FastAPI + Scrapy): Daily scraping, eligibility matching, notification delivery
2. **Database Layer** (SQLite): Scheme storage, beneficiary profiles, application tracking
3. **Frontend PWA** (React + GSAP): Document upload, form generation, voice guidance
4. **OCR Pipeline** (Tesseract): Document text extraction and data population
5. **Integration Layer**: Voter lists, ration card databases, WhatsApp/SMS APIs

The system targets a pilot deployment of 5,000 Vizag citizens with a goal of 75% application approval rate and ₹8.5Cr in unlocked benefits, with scalability to 1M+ citizens statewide.

## Architecture

### System Components

```
┌─────────────────────────────────────────────────────────────────┐
│                         React PWA (Frontend)                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │  Document    │  │   Form       │  │   Voice      │         │
│  │  Upload UI   │  │  Generator   │  │  Guidance    │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
└────────────────────────────┬────────────────────────────────────┘
                             │ HTTPS/REST API
┌────────────────────────────┴────────────────────────────────────┐
│                      FastAPI Backend                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │   Scraper    │  │   Matcher    │  │  Notifier    │         │
│  │   Service    │  │   Service    │  │   Service    │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │     OCR      │  │     Form     │  │    Auth      │         │
│  │   Service    │  │   Service    │  │   Service    │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
└────────────────────────────┬────────────────────────────────────┘
                             │
┌────────────────────────────┴────────────────────────────────────┐
│                      SQLite Database                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │   Schemes    │  │ Beneficiaries│  │ Applications │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │  Documents   │  │ Notifications│  │    Audit     │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
└─────────────────────────────────────────────────────────────────┘

External Integrations:
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│  Government  │  │  WhatsApp    │  │  Voter List  │
│   Websites   │  │     API      │  │   Database   │
└──────────────┘  └──────────────┘  └──────────────┘
```

### Technology Stack

**Backend:**
- FastAPI: REST API framework with async support
- Scrapy: Web scraping framework with scheduling
- APScheduler: Cron-like job scheduling for daily scrapes
- Tesseract OCR: Document text extraction
- SQLAlchemy: Database ORM
- Pydantic: Data validation and serialization

**Frontend:**
- React 18: UI framework
- GSAP: Animation library for smooth transitions
- Workbox: Service worker for PWA capabilities
- React Query: Data fetching and caching
- Axios: HTTP client

**Database:**
- SQLite: Embedded database for pilot (PostgreSQL for scale)

**Infrastructure:**
- Railway: Deployment platform
- GitHub Actions: CI/CD pipeline
- Prometheus: Metrics collection
- Sentry: Error tracking

### Deployment Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      Railway Platform                        │
│                                                              │
│  ┌────────────────┐         ┌────────────────┐            │
│  │  FastAPI App   │◄────────┤  SQLite Volume │            │
│  │  (Gunicorn)    │         │  (Persistent)  │            │
│  └────────┬───────┘         └────────────────┘            │
│           │                                                 │
│  ┌────────┴───────┐         ┌────────────────┐            │
│  │  Static Files  │         │  Scrapy Worker │            │
│  │  (React Build) │         │  (Scheduled)   │            │
│  └────────────────┘         └────────────────┘            │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

## Components and Interfaces

### 1. Scraper Service

**Purpose:** Extract scheme information from government websites daily

**Key Classes:**
- `SchemeSpider`: Scrapy spider for each government website
- `ScraperScheduler`: APScheduler job for 3 AM daily execution
- `SchemeParser`: Parse HTML and extract structured data
- `SchemeValidator`: Validate extracted data completeness

**API Endpoints:**
- `POST /api/scraper/trigger`: Manually trigger scraping (admin only)
- `GET /api/scraper/status`: Get last scrape status and timestamp
- `GET /api/scraper/logs`: Retrieve scraping logs

**Scrapy Spider Configuration:**
```python
class SSPensionsSpider(scrapy.Spider):
    name = "sspensions"
    start_urls = ["https://sspensions.ap.gov.in/schemes"]
    
    def parse(self, response):
        # Extract scheme cards
        # Parse name, benefit, eligibility, documents, deadline
        # Yield SchemeItem
```

**Scheduling:**
```python
scheduler = AsyncIOScheduler()
scheduler.add_job(
    run_all_scrapers,
    trigger='cron',
    hour=3,
    minute=0,
    id='daily_scrape'
)
```

### 2. Matcher Service

**Purpose:** Evaluate beneficiary eligibility against scheme rules

**Key Classes:**
- `EligibilityMatcher`: Main matching engine
- `RuleEngine`: Evaluate logical expressions on beneficiary attributes
- `SchemeRanker`: Sort matched schemes by benefit amount

**Rule Expression Format:**
```python
# Example eligibility rules
NTR_BHAROSA = "age >= 65 AND state == 'AP'"
RYTHU_BHAROSA = "occupation == 'farmer' AND farmer_cert == True"
JAGANANNA_VIDYA = "student == True AND family_income < 250000"
APATHBANDHU = "marital_status == 'widow' AND age >= 18"
YUVA_NESTHAM = "unemployed == True AND age >= 22 AND age <= 35"
```

**API Endpoints:**
- `POST /api/matcher/evaluate`: Evaluate eligibility for a beneficiary
- `GET /api/matcher/schemes/{beneficiary_id}`: Get matched schemes
- `POST /api/matcher/bulk`: Batch evaluate multiple beneficiaries

**Matching Algorithm:**
```python
def match_schemes(beneficiary: Beneficiary) -> List[MatchedScheme]:
    active_schemes = get_active_schemes()
    matched = []
    
    for scheme in active_schemes:
        if evaluate_rule(scheme.eligibility_rule, beneficiary):
            confidence = calculate_confidence(beneficiary, scheme)
            matched.append(MatchedScheme(
                scheme=scheme,
                confidence=confidence,
                missing_docs=find_missing_docs(beneficiary, scheme)
            ))
    
    return sorted(matched, key=lambda x: x.scheme.benefit_amount, reverse=True)
```

### 3. Notifier Service

**Purpose:** Send WhatsApp/SMS notifications in Telugu

**Key Classes:**
- `NotificationDispatcher`: Route to WhatsApp or SMS
- `TeluguMessageFormatter`: Format messages in Telugu
- `RetryHandler`: Exponential backoff retry logic
- `DeduplicationCache`: Prevent duplicate notifications

**API Endpoints:**
- `POST /api/notifier/send`: Send notification to beneficiary
- `GET /api/notifier/status/{notification_id}`: Check delivery status
- `POST /api/notifier/bulk`: Send batch notifications

**Message Templates:**
```python
SCHEME_NOTIFICATION_TEMPLATE = """
🎯 {scheme_name}
💰 ₹{benefit_amount}
📅 చివరి తేదీ: {deadline}
📄 అవసరమైన పత్రాలు: {documents}
👉 ఇప్పుడే అప్లై చేయండి: {app_link}
"""

# Example: "🚜 Rythu Bharosa ₹13K! Cert పంపండి"
```

**Retry Logic:**
```python
async def send_with_retry(notification: Notification):
    max_retries = 3
    backoff_seconds = [60, 300, 900]  # 1min, 5min, 15min
    
    for attempt in range(max_retries):
        try:
            if notification.phone_has_whatsapp:
                await send_whatsapp(notification)
            else:
                await send_sms(notification)
            return True
        except Exception as e:
            if attempt < max_retries - 1:
                await asyncio.sleep(backoff_seconds[attempt])
            else:
                await alert_admin(notification, e)
                return False
```

### 4. OCR Service

**Purpose:** Extract text from uploaded documents using Tesseract

**Key Classes:**
- `TesseractOCR`: Wrapper for Tesseract engine
- `DocumentPreprocessor`: Image rotation, skew correction, enhancement
- `FieldExtractor`: Extract specific fields (Aadhaar, name, DOB, etc.)
- `ConfidenceValidator`: Flag low-confidence extractions

**API Endpoints:**
- `POST /api/ocr/extract`: Upload document and extract text
- `GET /api/ocr/result/{job_id}`: Get extraction results
- `POST /api/ocr/verify`: Manual verification of flagged fields

**Document Processing Pipeline:**
```python
async def process_document(file: UploadFile, doc_type: str):
    # 1. Preprocess image
    image = await load_image(file)
    image = auto_rotate(image)
    image = correct_skew(image)
    image = enhance_contrast(image)
    
    # 2. Run OCR (Telugu + English)
    text = pytesseract.image_to_string(
        image,
        lang='tel+eng',
        config='--psm 6'
    )
    
    # 3. Extract fields based on document type
    if doc_type == 'aadhaar':
        fields = extract_aadhaar_fields(text)
    elif doc_type == 'income_cert':
        fields = extract_income_fields(text)
    
    # 4. Calculate confidence scores
    for field, value in fields.items():
        confidence = calculate_confidence(value, text)
        if confidence < 0.8:
            fields[field] = {'value': value, 'needs_verification': True}
    
    return fields
```

**Field Extraction Patterns:**
```python
AADHAAR_PATTERNS = {
    'aadhaar_number': r'\d{4}\s\d{4}\s\d{4}',
    'dob': r'DOB[:\s]+(\d{2}/\d{2}/\d{4})',
    'gender': r'(Male|Female|మగ|ఆడ)',
}

INCOME_CERT_PATTERNS = {
    'annual_income': r'Annual Income[:\s]+₹?\s*(\d+)',
    'issue_date': r'Date[:\s]+(\d{2}/\d{2}/\d{4})',
}
```

### 5. Form Service

**Purpose:** Generate Meeseva-ready PDF application forms

**Key Classes:**
- `PDFGenerator`: Create PDF from template and data
- `FormFiller`: Populate form fields with beneficiary data
- `QRCodeGenerator`: Generate verification QR codes
- `TemplateManager`: Manage scheme-specific form templates

**API Endpoints:**
- `POST /api/forms/generate`: Generate application form
- `GET /api/forms/download/{form_id}`: Download generated PDF
- `GET /api/forms/templates`: List available form templates

**PDF Generation:**
```python
from reportlab.pdfgen import canvas
from reportlab.lib.pagesizes import A4
import qrcode

def generate_application_form(beneficiary: Beneficiary, scheme: Scheme):
    pdf = canvas.Canvas(f"application_{beneficiary.id}_{scheme.id}.pdf", pagesize=A4)
    
    # Header
    pdf.setFont("NotoSansTelugu", 16)
    pdf.drawString(100, 800, f"{scheme.name_telugu}")
    
    # Beneficiary details
    pdf.setFont("NotoSansTelugu", 12)
    pdf.drawString(100, 750, f"పేరు: {beneficiary.name}")
    pdf.drawString(100, 730, f"వయస్సు: {beneficiary.age}")
    pdf.drawString(100, 710, f"ఆధార్: {beneficiary.aadhaar_masked}")
    
    # Scheme details
    pdf.drawString(100, 670, f"ప్రయోజనం: ₹{scheme.benefit_amount}")
    pdf.drawString(100, 650, f"చివరి తేదీ: {scheme.deadline}")
    
    # Required documents checklist
    y = 610
    for doc in scheme.required_documents:
        status = "✓" if doc in beneficiary.uploaded_docs else "✗"
        pdf.drawString(100, y, f"{status} {doc}")
        y -= 20
    
    # QR code for verification
    qr_data = f"{beneficiary.id}|{scheme.id}|{datetime.now().isoformat()}"
    qr_img = qrcode.make(qr_data)
    pdf.drawInlineImage(qr_img, 450, 700, width=100, height=100)
    
    # Meeseva instructions
    pdf.drawString(100, 200, f"Meeseva Center: {get_nearest_center(beneficiary.location)}")
    pdf.drawString(100, 180, f"Counter: 7, Time: 11:00 AM")
    
    pdf.save()
    return pdf
```

### 6. React PWA Frontend

**Purpose:** Mobile-friendly interface for document upload and form generation

**Key Components:**
- `DocumentUploadPage`: Camera/gallery upload with progress
- `SchemeListPage`: Display matched schemes
- `FormGeneratorPage`: Generate and download application forms
- `ProfilePage`: Manage beneficiary profile
- `VoiceGuidance`: Telugu audio instructions

**Component Structure:**
```
src/
├── components/
│   ├── DocumentUpload.jsx
│   ├── SchemeCard.jsx
│   ├── FormPreview.jsx
│   ├── VoicePlayer.jsx
│   └── ProgressIndicator.jsx
├── pages/
│   ├── HomePage.jsx
│   ├── UploadPage.jsx
│   ├── SchemesPage.jsx
│   ├── FormsPage.jsx
│   └── ProfilePage.jsx
├── services/
│   ├── api.js
│   ├── storage.js
│   └── offline.js
├── hooks/
│   ├── useDocumentUpload.js
│   ├── useSchemes.js
│   └── useVoiceGuidance.js
└── utils/
    ├── compression.js
    ├── validation.js
    └── telugu.js
```

**Document Upload Component:**
```jsx
import { useCallback, useState } from 'react';
import { useDropzone } from 'react-dropzone';
import imageCompression from 'browser-image-compression';

function DocumentUpload({ docType, onUploadComplete }) {
  const [progress, setProgress] = useState(0);
  const [uploading, setUploading] = useState(false);
  
  const onDrop = useCallback(async (acceptedFiles) => {
    setUploading(true);
    
    for (const file of acceptedFiles) {
      // Compress image
      const compressed = await imageCompression(file, {
        maxSizeMB: 1,
        maxWidthOrHeight: 1920
      });
      
      // Upload with progress
      const formData = new FormData();
      formData.append('file', compressed);
      formData.append('doc_type', docType);
      
      await axios.post('/api/ocr/extract', formData, {
        onUploadProgress: (e) => {
          setProgress(Math.round((e.loaded * 100) / e.total));
        }
      });
    }
    
    setUploading(false);
    onUploadComplete();
  }, [docType]);
  
  const { getRootProps, getInputProps } = useDropzone({
    onDrop,
    accept: {'image/*': [], 'application/pdf': []}
  });
  
  return (
    <div {...getRootProps()} className="upload-zone">
      <input {...getInputProps()} />
      {uploading ? (
        <ProgressBar value={progress} />
      ) : (
        <p>📸 పత్రం అప్లోడ్ చేయండి</p>
      )}
    </div>
  );
}
```

**GSAP Animations:**
```jsx
import gsap from 'gsap';
import { useEffect, useRef } from 'react';

function SchemeCard({ scheme }) {
  const cardRef = useRef();
  
  useEffect(() => {
    gsap.from(cardRef.current, {
      opacity: 0,
      y: 50,
      duration: 0.6,
      ease: 'power3.out'
    });
  }, []);
  
  return (
    <div ref={cardRef} className="scheme-card">
      <h3>{scheme.name_telugu}</h3>
      <p className="benefit">₹{scheme.benefit_amount}</p>
      <button onClick={() => generateForm(scheme)}>
        అప్లై చేయండి
      </button>
    </div>
  );
}
```

**Service Worker for Offline Support:**
```javascript
// service-worker.js
import { precacheAndRoute } from 'workbox-precaching';
import { registerRoute } from 'workbox-routing';
import { CacheFirst, NetworkFirst } from 'workbox-strategies';

// Precache static assets
precacheAndRoute(self.__WB_MANIFEST);

// Cache API responses
registerRoute(
  ({ url }) => url.pathname.startsWith('/api/schemes'),
  new CacheFirst({
    cacheName: 'schemes-cache',
    plugins: [
      new ExpirationPlugin({ maxAgeSeconds: 24 * 60 * 60 }) // 24 hours
    ]
  })
);

// Network-first for dynamic data
registerRoute(
  ({ url }) => url.pathname.startsWith('/api/beneficiary'),
  new NetworkFirst({
    cacheName: 'beneficiary-cache'
  })
);

// Queue failed uploads for retry
self.addEventListener('sync', (event) => {
  if (event.tag === 'upload-documents') {
    event.waitUntil(retryFailedUploads());
  }
});
```

### 7. Integration Layer

**Purpose:** Connect with external data sources

**Key Integrations:**
- Voter List Database: Import beneficiary data
- Ration Card Database: Import household data
- WhatsApp Business API: Send notifications
- SMS Gateway: Fallback notifications

**Data Import Pipeline:**
```python
async def import_voter_list(file_path: str):
    """Import beneficiaries from voter list CSV"""
    df = pd.read_csv(file_path)
    
    for _, row in df.iterrows():
        beneficiary = Beneficiary(
            name=row['name'],
            age=calculate_age(row['dob']),
            address=row['address'],
            voter_id=row['voter_id'],
            data_source='voter_list'
        )
        
        # Deduplicate
        existing = find_duplicate(beneficiary)
        if existing:
            merge_beneficiary_data(existing, beneficiary)
        else:
            db.add(beneficiary)
    
    db.commit()
    
    # Trigger eligibility matching for new beneficiaries
    await match_all_new_beneficiaries()
```

## Data Models

### Database Schema

**Schemes Table:**
```python
class Scheme(Base):
    __tablename__ = 'schemes'
    
    id = Column(Integer, primary_key=True)
    name = Column(String, nullable=False)
    name_telugu = Column(String, nullable=False)
    benefit_amount = Column(Integer, nullable=False)  # in rupees
    eligibility_rule = Column(Text, nullable=False)  # logical expression
    required_documents = Column(JSON, nullable=False)  # list of doc types
    application_deadline = Column(Date)
    source_url = Column(String)
    category = Column(String)  # seniors, farmers, students, widows, unemployed
    active = Column(Boolean, default=True)
    created_at = Column(DateTime, default=datetime.utcnow)
    updated_at = Column(DateTime, onupdate=datetime.utcnow)
    
    # Versioning for historical tracking
    version = Column(Integer, default=1)
    previous_version_id = Column(Integer, ForeignKey('schemes.id'))
```

**Beneficiaries Table:**
```python
class Beneficiary(Base):
    __tablename__ = 'beneficiaries'
    
    id = Column(Integer, primary_key=True)
    name = Column(String, nullable=False)
    age = Column(Integer, nullable=False)
    gender = Column(String)
    phone = Column(String, nullable=False, unique=True)
    aadhaar_number = Column(String, unique=True)  # encrypted
    voter_id = Column(String)
    ration_card_number = Column(String)
    
    # Profile attributes for matching
    occupation = Column(String)
    marital_status = Column(String)
    student = Column(Boolean, default=False)
    unemployed = Column(Boolean, default=False)
    farmer_cert = Column(Boolean, default=False)
    
    # Location
    district = Column(String)
    mandal = Column(String)
    village = Column(String)
    address = Column(Text)
    
    # Income verification
    annual_income = Column(Integer)
    income_source = Column(String)  # self-reported, voter_list, ration_card, estimated
    
    # Data lineage
    data_source = Column(String)  # voter_list, ration_card, self_registered
    
    # Pilot program filtering
    pilot_region = Column(Boolean, default=False)
    
    created_at = Column(DateTime, default=datetime.utcnow)
    updated_at = Column(DateTime, onupdate=datetime.utcnow)
    
    # Relationships
    documents = relationship('Document', back_populates='beneficiary')
    notifications = relationship('Notification', back_populates='beneficiary')
    applications = relationship('Application', back_populates='beneficiary')
```

**Documents Table:**
```python
class Document(Base):
    __tablename__ = 'documents'
    
    id = Column(Integer, primary_key=True)
    beneficiary_id = Column(Integer, ForeignKey('beneficiaries.id'))
    doc_type = Column(String, nullable=False)  # aadhaar, income_cert, etc.
    file_path = Column(String, nullable=False)  # encrypted storage path
    
    # OCR extraction results
    extracted_text = Column(Text)
    extracted_fields = Column(JSON)  # {field: {value, confidence}}
    needs_verification = Column(Boolean, default=False)
    
    uploaded_at = Column(DateTime, default=datetime.utcnow)
    expires_at = Column(DateTime)  # auto-delete after 90 days
    
    beneficiary = relationship('Beneficiary', back_populates='documents')
```

**Applications Table:**
```python
class Application(Base):
    __tablename__ = 'applications'
    
    id = Column(Integer, primary_key=True)
    beneficiary_id = Column(Integer, ForeignKey('beneficiaries.id'))
    scheme_id = Column(Integer, ForeignKey('schemes.id'))
    
    status = Column(String, default='generated')  # generated, submitted, approved, rejected
    form_path = Column(String)  # path to generated PDF
    
    # Tracking
    generated_at = Column(DateTime, default=datetime.utcnow)
    submitted_at = Column(DateTime)
    outcome_at = Column(DateTime)
    
    # Meeseva details
    meeseva_center = Column(String)
    application_number = Column(String)
    
    beneficiary = relationship('Beneficiary', back_populates='applications')
    scheme = relationship('Scheme')
```

**Notifications Table:**
```python
class Notification(Base):
    __tablename__ = 'notifications'
    
    id = Column(Integer, primary_key=True)
    beneficiary_id = Column(Integer, ForeignKey('beneficiaries.id'))
    scheme_id = Column(Integer, ForeignKey('schemes.id'))
    
    message = Column(Text, nullable=False)
    channel = Column(String, nullable=False)  # whatsapp, sms
    status = Column(String, default='pending')  # pending, sent, failed
    
    # Retry tracking
    attempts = Column(Integer, default=0)
    last_attempt_at = Column(DateTime)
    
    # Deduplication
    sent_at = Column(DateTime)
    
    created_at = Column(DateTime, default=datetime.utcnow)
    
    beneficiary = relationship('Beneficiary', back_populates='notifications')
    scheme = relationship('Scheme')
```

**Scrape Logs Table:**
```python
class ScrapeLog(Base):
    __tablename__ = 'scrape_logs'
    
    id = Column(Integer, primary_key=True)
    source = Column(String, nullable=False)  # sspensions, meeseva, jnanabhumi
    status = Column(String, nullable=False)  # success, partial, failed
    
    schemes_found = Column(Integer, default=0)
    schemes_updated = Column(Integer, default=0)
    schemes_new = Column(Integer, default=0)
    
    error_message = Column(Text)
    
    started_at = Column(DateTime, nullable=False)
    completed_at = Column(DateTime)
```

**Analytics Table:**
```python
class Analytics(Base):
    __tablename__ = 'analytics'
    
    id = Column(Integer, primary_key=True)
    date = Column(Date, nullable=False)
    
    # Registration metrics
    new_beneficiaries = Column(Integer, default=0)
    total_beneficiaries = Column(Integer, default=0)
    
    # Notification metrics
    notifications_sent = Column(Integer, default=0)
    notification_delivery_rate = Column(Float)
    
    # Application metrics
    applications_generated = Column(Integer, default=0)
    applications_submitted = Column(Integer, default=0)
    applications_approved = Column(Integer, default=0)
    approval_rate = Column(Float)
    
    # Benefit metrics
    total_benefits_unlocked = Column(Integer, default=0)  # in rupees
    
    # Pilot metrics
    pilot_beneficiaries = Column(Integer, default=0)
    pilot_approval_rate = Column(Float)
```

### API Request/Response Models

**Pydantic Models:**
```python
from pydantic import BaseModel, Field
from typing import List, Optional
from datetime import date, datetime

class SchemeResponse(BaseModel):
    id: int
    name: str
    name_telugu: str
    benefit_amount: int
    category: str
    required_documents: List[str]
    application_deadline: Optional[date]
    
    class Config:
        from_attributes = True

class BeneficiaryCreate(BaseModel):
    name: str = Field(..., min_length=1)
    age: int = Field(..., ge=0, le=120)
    phone: str = Field(..., regex=r'^\+91\d{10}$')
    district: str
    occupation: Optional[str]
    
class MatchedSchemeResponse(BaseModel):
    scheme: SchemeResponse
    confidence: float = Field(..., ge=0, le=1)
    missing_documents: List[str]
    estimated_benefit: int

class OCRExtractionResponse(BaseModel):
    doc_type: str
    fields: dict  # {field_name: {value: str, confidence: float, needs_verification: bool}}
    raw_text: str

class FormGenerationRequest(BaseModel):
    beneficiary_id: int
    scheme_id: int
    
class FormGenerationResponse(BaseModel):
    form_id: int
    download_url: str
    meeseva_center: str
    missing_documents: List[str]
```


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property Reflection

After analyzing all 120 acceptance criteria, I identified the following redundancies:
- Properties 4.2 and 4.5 both test notification message completeness - combined into one property
- Properties 11.1 and 11.2 both test profile validation - combined into one property
- Properties 15.1 and 15.2 both test geographic filtering - combined into one property
- Properties 14.1 and 14.2 both test data import round-trips - combined into one property

The following properties provide unique validation value and will be implemented:

### Data Persistence Properties

**Property 1: Scheme Storage Round-Trip**
*For any* valid scheme data extracted by the scraper, storing it in the database then retrieving it should produce equivalent scheme information (name, benefit amount, eligibility criteria, required documents, deadline).
**Validates: Requirements 1.3, 2.1**

**Property 2: Scheme Versioning Preservation**
*For any* scheme that is updated, the previous version should remain retrievable from the database with its original timestamp and data.
**Validates: Requirements 2.2**

**Property 3: Beneficiary Profile Round-Trip**
*For any* valid beneficiary profile, creating or updating it then retrieving it should produce equivalent profile data.
**Validates: Requirements 11.3**

**Property 4: Data Import Round-Trip**
*For any* valid beneficiary data imported from external sources (voter lists, ration card databases), storing it then retrieving it should produce equivalent beneficiary records.
**Validates: Requirements 14.1, 14.2**

**Property 5: Application Form Round-Trip**
*For any* generated application form, storing it then retrieving it should produce an equivalent PDF document.
**Validates: Requirements 8.1**

**Property 6: Database Backup Round-Trip**
*For any* database state, creating a backup then restoring it should produce an equivalent database with all schemes, beneficiaries, and applications intact.
**Validates: Requirements 20.6**

### Validation Properties

**Property 7: Scheme Required Fields Validation**
*For any* scheme data, if required fields (name, benefit amount, eligibility criteria) are missing, the database should reject the storage operation.
**Validates: Requirements 2.4**

**Property 8: Beneficiary Profile Validation**
*For any* beneficiary profile, if required fields (name, age, contact) are missing or invalid, the system should reject the creation operation.
**Validates: Requirements 11.1, 11.2**

**Property 9: Scheme Rule Syntax Validation**
*For any* eligibility rule expression, if the syntax is invalid (unmatched parentheses, undefined operators, invalid field names), the system should reject the scheme configuration.
**Validates: Requirements 13.4**

**Property 10: File Type Validation**
*For any* uploaded file, if the file type is not in the allowed list (JPEG, PNG, PDF), the upload should be rejected.
**Validates: Requirements 5.1**

### Eligibility Matching Properties

**Property 11: Scheme Matching Completeness**
*For any* beneficiary profile, the matcher should evaluate eligibility against all active schemes in the database.
**Validates: Requirements 3.1**

**Property 12: Rule-Based Matching Correctness**
*For any* beneficiary and scheme, if the beneficiary's attributes satisfy the scheme's eligibility rule expression, the matcher should return that scheme as a match.
**Validates: Requirements 3.2**

**Property 13: Matched Schemes Ranking**
*For any* set of matched schemes for a beneficiary, the returned list should be sorted in descending order by benefit amount.
**Validates: Requirements 3.3**

**Property 14: Incomplete Data Flagging**
*For any* beneficiary with missing data required for a scheme's eligibility evaluation, that scheme should be flagged as "requires verification" in the results.
**Validates: Requirements 3.5**

**Property 15: Profile Update Re-Evaluation**
*For any* beneficiary profile update that changes eligibility-relevant fields (age, occupation, income), the system should re-evaluate scheme matches and the results should differ if eligibility changed.
**Validates: Requirements 11.4**

**Property 16: New Scheme Evaluation**
*For any* newly added scheme, all existing beneficiaries should be evaluated for eligibility against that scheme.
**Validates: Requirements 13.5**

### Query and Filtering Properties

**Property 17: Category Filtering Correctness**
*For any* beneficiary category filter (seniors, farmers, students, widows, unemployed), all returned schemes should have that category value.
**Validates: Requirements 2.3**

**Property 18: Geographic Filtering Correctness**
*For any* pilot region filter, all processed beneficiaries should have addresses within the configured pilot regions.
**Validates: Requirements 15.1, 15.2**

**Property 19: Active Scheme Filtering**
*For any* query for active schemes, all returned schemes should have active=true, and deactivated schemes should not appear.
**Validates: Requirements 13.6**

### Notification Properties

**Property 20: Notification Message Completeness**
*For any* generated notification message, it should contain the scheme name in Telugu, benefit amount, application deadline, and required documents list.
**Validates: Requirements 4.2, 4.5**

**Property 21: Notification Channel Selection**
*For any* beneficiary, if WhatsApp is available for their phone number, the notifier should use WhatsApp; otherwise, it should use SMS.
**Validates: Requirements 4.3**

**Property 22: Notification Deduplication**
*For any* beneficiary and scheme, if a notification was sent within the last 30 days, attempting to send another notification for the same scheme should be blocked.
**Validates: Requirements 4.6**

**Property 23: Failed Notification Retry Queueing**
*For any* notification that fails to deliver, it should be added to the retry queue with attempt count incremented.
**Validates: Requirements 17.3**

### OCR and Document Processing Properties

**Property 24: Low Confidence Field Flagging**
*For any* OCR extraction result, if a field's confidence score is below 0.8, that field should be marked with needs_verification=true.
**Validates: Requirements 6.3**

**Property 25: OCR Data Population**
*For any* successful OCR extraction from a document, the extracted fields should be populated in the corresponding beneficiary profile fields.
**Validates: Requirements 6.5**

**Property 26: Image Rotation Invariance**
*For any* document image, rotating it by 90, 180, or 270 degrees should not prevent text extraction (after preprocessing).
**Validates: Requirements 6.6**

**Property 27: Image Compression Size Reduction**
*For any* uploaded image, the compressed version should have a smaller file size than the original.
**Validates: Requirements 5.5**

### Form Generation Properties

**Property 28: Form Field Pre-Filling**
*For any* generated application form, all beneficiary profile fields that have values should appear in the corresponding form fields.
**Validates: Requirements 8.2**

**Property 29: QR Code Presence**
*For any* generated application form PDF, it should contain a valid QR code that encodes the beneficiary ID, scheme ID, and generation timestamp.
**Validates: Requirements 8.3**

**Property 30: Missing Documents Listing**
*For any* beneficiary applying for a scheme, if required documents are not uploaded, the generated form should list all missing document types.
**Validates: Requirements 8.4**

### Income Verification Properties

**Property 31: Household Income Aggregation**
*For any* household with multiple family members, the calculated household income should equal the sum of all family members' individual incomes.
**Validates: Requirements 7.2**

**Property 32: Income Discrepancy Flagging**
*For any* beneficiary with income data from multiple sources, if the difference between any two sources exceeds 20%, the beneficiary should be flagged for manual review.
**Validates: Requirements 7.4**

**Property 33: Income Verification Audit Logging**
*For any* income verification calculation, an audit log entry should be created containing the calculation method, data sources used, and result.
**Validates: Requirements 7.5**

### Data Deduplication Properties

**Property 34: Beneficiary Deduplication**
*For any* two beneficiary records with the same Aadhaar number, voter ID, or exact name+address match, only one beneficiary should exist in the database after import.
**Validates: Requirements 14.3**

**Property 35: Profile Merging on Import**
*For any* existing beneficiary, when new data is imported for the same person, the profile should be updated with merged information rather than creating a duplicate.
**Validates: Requirements 14.4**

### Data Lineage Properties

**Property 36: Data Source Tracking**
*For any* beneficiary profile field, the system should track which data source (voter_list, ration_card, self_registered, ocr_extracted) provided that field's value.
**Validates: Requirements 14.5**

### Error Handling Properties

**Property 37: Scraping Error Logging and Continuation**
*For any* scraping error on one government website, the error should be logged and scraping should continue with remaining websites without crashing.
**Validates: Requirements 1.4**

**Property 38: Scrape Completion Recording**
*For any* scraping run (successful or failed), a scrape log entry should be created with completion timestamp, status, and schemes processed count.
**Validates: Requirements 1.6**

**Property 39: Import Error Logging and Continuation**
*For any* data import error on one record, the error should be logged and import should continue processing remaining records without crashing.
**Validates: Requirements 14.6**

**Property 40: Scraping Failure Cache Fallback**
*For any* scraping failure, the system should use cached scheme data from the previous successful scrape for matching operations.
**Validates: Requirements 17.1**

**Property 41: Critical Error Admin Alerting**
*For any* critical error (database failure, notification system down, etc.), an alert should be sent to administrators.
**Validates: Requirements 17.6**

### Analytics Properties

**Property 42: Event Tracking Completeness**
*For any* user action (view notification, generate form, report outcome), an analytics event should be recorded with timestamp and user ID.
**Validates: Requirements 12.1**

**Property 43: Approval Rate Calculation**
*For any* set of applications for a scheme, the approval rate should equal (approved applications / total applications) * 100.
**Validates: Requirements 12.2**

**Property 44: Low Approval Rate Alerting**
*For any* scheme with approval rate below 60%, an administrator alert should be generated.
**Validates: Requirements 12.3**

**Property 45: Total Benefits Calculation**
*For any* set of approved applications, the total benefits unlocked should equal the sum of benefit amounts for all approved applications.
**Validates: Requirements 12.4**

**Property 46: Pilot Metrics Segmentation**
*For any* pilot region, calculated metrics (registration rate, approval rate) should only include beneficiaries within that pilot region.
**Validates: Requirements 15.3**

### Security Properties

**Property 47: Sensitive Data Encryption at Rest**
*For any* stored sensitive data (Aadhaar number, income, document files), the stored value should be encrypted using AES-256.
**Validates: Requirements 19.1**

**Property 48: Data Access Authentication and Logging**
*For any* attempt to access beneficiary data, authentication should be required and the access attempt should be logged with user ID, timestamp, and data accessed.
**Validates: Requirements 19.3**

**Property 49: Role-Based Access Control**
*For any* user with a specific role (admin, operator, beneficiary), only operations permitted for that role should be allowed; unauthorized operations should be rejected.
**Validates: Requirements 19.4**

**Property 50: Aadhaar Image Non-Retention**
*For any* uploaded Aadhaar card image, the image file should not be stored permanently; only extracted text and fields should be retained.
**Validates: Requirements 19.6**

### Rate Limiting Properties

**Property 51: Request Rate Limiting**
*For any* user making more than 100 requests per minute, subsequent requests should be rejected with a 429 status code.
**Validates: Requirements 18.5**

### Logging Properties

**Property 52: Structured JSON Logging**
*For any* log entry, it should be valid JSON with required fields (timestamp, level, message, context).
**Validates: Requirements 20.3**

## Error Handling

### Error Categories

**1. External Service Failures:**
- Government website unavailable during scraping
- WhatsApp/SMS API failures
- Voter list/ration card database connection failures

**Strategy:** Use cached data, retry with exponential backoff, fallback to alternative channels, alert administrators after threshold.

**2. Data Quality Issues:**
- OCR extraction low confidence
- Missing required documents
- Income data discrepancies
- Invalid eligibility rule syntax

**Strategy:** Flag for manual verification, provide clear error messages in Telugu, allow manual data entry fallback.

**3. System Errors:**
- Database connection failures
- Disk space exhaustion
- Memory issues during large batch processing

**Strategy:** Implement circuit breakers, graceful degradation, transaction rollbacks, health check monitoring.

**4. User Input Errors:**
- Invalid file formats
- Missing required profile fields
- Malformed phone numbers

**Strategy:** Client-side validation, clear error messages in Telugu, helpful suggestions for correction.

### Error Response Format

```python
class ErrorResponse(BaseModel):
    error_code: str  # e.g., "INVALID_DOCUMENT_TYPE"
    message: str  # English message
    message_telugu: str  # Telugu translation
    details: Optional[dict]  # Additional context
    retry_after: Optional[int]  # Seconds to wait before retry
    
# Example
{
    "error_code": "OCR_LOW_CONFIDENCE",
    "message": "Document text extraction confidence is low",
    "message_telugu": "పత్రం టెక్స్ట్ ఎక్స్ట్రాక్షన్ నమ్మకం తక్కువగా ఉంది",
    "details": {
        "fields_needing_verification": ["aadhaar_number", "dob"],
        "confidence_scores": {"aadhaar_number": 0.65, "dob": 0.72}
    }
}
```

### Circuit Breaker Pattern

```python
from circuitbreaker import circuit

@circuit(failure_threshold=5, recovery_timeout=60)
async def scrape_government_website(url: str):
    """Scrape with circuit breaker to prevent cascading failures"""
    response = await http_client.get(url, timeout=30)
    return parse_schemes(response.html)

# If 5 consecutive failures occur, circuit opens for 60 seconds
# During open circuit, use cached data immediately without attempting scrape
```

### Retry Configuration

```python
RETRY_CONFIG = {
    'whatsapp_notification': {
        'max_attempts': 3,
        'backoff_seconds': [60, 300, 900],  # 1min, 5min, 15min
        'fallback': 'sms'
    },
    'sms_notification': {
        'max_attempts': 3,
        'backoff_seconds': [120, 600, 1800],  # 2min, 10min, 30min
        'fallback': 'admin_alert'
    },
    'database_operation': {
        'max_attempts': 3,
        'backoff_seconds': [1, 5, 15],
        'fallback': 'error_response'
    },
    'ocr_extraction': {
        'max_attempts': 2,
        'backoff_seconds': [5, 15],
        'fallback': 'manual_entry'
    }
}
```

## Testing Strategy

### Dual Testing Approach

The system requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests:** Verify specific examples, edge cases, and error conditions
- Specific scheme matching examples (NTR Bharosa for 65+ seniors)
- Edge cases (empty document uploads, malformed Aadhaar numbers)
- Error conditions (database connection failures, invalid file types)
- Integration points between components

**Property Tests:** Verify universal properties across all inputs
- Round-trip properties (store→retrieve, parse→format)
- Invariants (sorted order, data completeness)
- Validation rules (required fields, syntax checking)
- Comprehensive input coverage through randomization

Both approaches are complementary and necessary. Unit tests catch concrete bugs in specific scenarios, while property tests verify general correctness across the input space.

### Property-Based Testing Configuration

**Library Selection:**
- Python: Hypothesis
- JavaScript/TypeScript: fast-check

**Test Configuration:**
- Minimum 100 iterations per property test (due to randomization)
- Each property test must reference its design document property
- Tag format: `# Feature: telugu-govt-scheme-assistant, Property {number}: {property_text}`

**Example Property Test:**
```python
from hypothesis import given, strategies as st
import hypothesis

# Feature: telugu-govt-scheme-assistant, Property 1: Scheme Storage Round-Trip
@given(st.builds(
    Scheme,
    name=st.text(min_size=1, max_size=100),
    benefit_amount=st.integers(min_value=1000, max_value=100000),
    eligibility_rule=st.sampled_from([
        "age >= 65",
        "occupation == 'farmer'",
        "student == True"
    ]),
    required_documents=st.lists(st.sampled_from([
        "aadhaar", "income_cert", "farmer_cert"
    ]), min_size=1, max_size=5)
))
@hypothesis.settings(max_examples=100)
def test_scheme_storage_round_trip(scheme):
    """For any valid scheme, storing then retrieving should produce equivalent data"""
    # Store
    stored_id = db.store_scheme(scheme)
    
    # Retrieve
    retrieved = db.get_scheme(stored_id)
    
    # Assert equivalence
    assert retrieved.name == scheme.name
    assert retrieved.benefit_amount == scheme.benefit_amount
    assert retrieved.eligibility_rule == scheme.eligibility_rule
    assert set(retrieved.required_documents) == set(scheme.required_documents)
```

**Example Unit Test:**
```python
def test_ntr_bharosa_matching():
    """Test specific example: 65+ senior should match NTR Bharosa"""
    beneficiary = Beneficiary(
        name="రాము",
        age=67,
        occupation="retired",
        state="AP"
    )
    
    ntr_bharosa = Scheme(
        name="NTR Bharosa",
        benefit_amount=4000,
        eligibility_rule="age >= 65 AND state == 'AP'"
    )
    
    matches = matcher.match_schemes(beneficiary)
    
    assert ntr_bharosa in matches
    assert matches[0].scheme.benefit_amount == 4000
```

### Test Coverage Goals

- Unit test coverage: 80%+ for core business logic
- Property test coverage: All 52 correctness properties implemented
- Integration test coverage: Critical user flows (upload→OCR→match→form)
- E2E test coverage: Demo workflow (scrape→match→notify→form in 5 minutes)

### Testing Tools

**Backend:**
- pytest: Test runner
- Hypothesis: Property-based testing
- pytest-asyncio: Async test support
- pytest-cov: Coverage reporting
- Faker: Test data generation

**Frontend:**
- Jest: Test runner
- React Testing Library: Component testing
- fast-check: Property-based testing
- MSW (Mock Service Worker): API mocking
- Playwright: E2E testing

### Continuous Integration

```yaml
# .github/workflows/test.yml
name: Test Suite

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      
      - name: Install dependencies
        run: |
          pip install -r requirements.txt
          pip install pytest hypothesis pytest-cov
      
      - name: Run unit tests
        run: pytest tests/unit -v --cov=src --cov-report=xml
      
      - name: Run property tests
        run: pytest tests/properties -v --hypothesis-show-statistics
      
      - name: Run integration tests
        run: pytest tests/integration -v
      
      - name: Upload coverage
        uses: codecov/codecov-action@v3
        with:
          file: ./coverage.xml
```

## Implementation Notes

### Technology Choices Rationale

**FastAPI over Flask/Django:**
- Native async support for concurrent scraping and notifications
- Automatic OpenAPI documentation
- Pydantic integration for data validation
- Better performance for I/O-bound operations

**Scrapy over BeautifulSoup:**
- Built-in scheduling and retry logic
- Concurrent request handling
- Middleware for error handling and logging
- Better suited for daily scraping at scale

**SQLite for Pilot, PostgreSQL for Scale:**
- SQLite: Zero configuration, embedded, perfect for 5K pilot
- PostgreSQL: When scaling to 1M+ users, migrate for better concurrency and replication

**React over Vue/Angular:**
- Larger ecosystem for PWA libraries
- Better GSAP integration
- Strong TypeScript support
- Easier to find developers in Indian market

**Tesseract over Cloud OCR:**
- Free and open source (no API costs)
- Supports Telugu language
- Can run offline
- Good enough accuracy for government documents

### Performance Optimizations

**1. Database Indexing:**
```sql
CREATE INDEX idx_beneficiary_phone ON beneficiaries(phone);
CREATE INDEX idx_beneficiary_aadhaar ON beneficiaries(aadhaar_number);
CREATE INDEX idx_beneficiary_pilot ON beneficiaries(pilot_region, district);
CREATE INDEX idx_scheme_active ON schemes(active, category);
CREATE INDEX idx_notification_dedup ON notifications(beneficiary_id, scheme_id, sent_at);
```

**2. Caching Strategy:**
```python
from functools import lru_cache
from cachetools import TTLCache

# Cache active schemes for 1 hour
scheme_cache = TTLCache(maxsize=100, ttl=3600)

@lru_cache(maxsize=1000)
def get_active_schemes(category: Optional[str] = None):
    """Cache active schemes to reduce database queries"""
    cache_key = f"schemes_{category}"
    if cache_key in scheme_cache:
        return scheme_cache[cache_key]
    
    schemes = db.query(Scheme).filter(Scheme.active == True)
    if category:
        schemes = schemes.filter(Scheme.category == category)
    
    result = schemes.all()
    scheme_cache[cache_key] = result
    return result
```

**3. Batch Processing:**
```python
async def match_all_beneficiaries_batch(batch_size: int = 1000):
    """Process beneficiaries in batches to avoid memory issues"""
    total = db.query(Beneficiary).count()
    
    for offset in range(0, total, batch_size):
        batch = db.query(Beneficiary).offset(offset).limit(batch_size).all()
        
        # Process batch concurrently
        tasks = [match_schemes(b) for b in batch]
        await asyncio.gather(*tasks)
        
        # Commit after each batch
        db.commit()
```

**4. Image Compression:**
```javascript
// Compress images before upload to reduce bandwidth
async function compressImage(file) {
  const options = {
    maxSizeMB: 1,
    maxWidthOrHeight: 1920,
    useWebWorker: true,
    fileType: 'image/jpeg'
  };
  
  return await imageCompression(file, options);
}
```

### Security Considerations

**1. Aadhaar Data Protection:**
```python
from cryptography.fernet import Fernet
import os

# Generate encryption key (store in environment variable)
ENCRYPTION_KEY = os.getenv('ENCRYPTION_KEY')
cipher = Fernet(ENCRYPTION_KEY)

def encrypt_aadhaar(aadhaar: str) -> str:
    """Encrypt Aadhaar number before storage"""
    return cipher.encrypt(aadhaar.encode()).decode()

def decrypt_aadhaar(encrypted: str) -> str:
    """Decrypt Aadhaar number for display (masked)"""
    decrypted = cipher.decrypt(encrypted.encode()).decode()
    return f"XXXX-XXXX-{decrypted[-4:]}"  # Show only last 4 digits
```

**2. API Authentication:**
```python
from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
import jwt

security = HTTPBearer()

def verify_token(credentials: HTTPAuthorizationCredentials = Depends(security)):
    """Verify JWT token for API access"""
    try:
        payload = jwt.decode(
            credentials.credentials,
            os.getenv('JWT_SECRET'),
            algorithms=['HS256']
        )
        return payload
    except jwt.InvalidTokenError:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid authentication token"
        )

@app.get("/api/beneficiary/{id}")
async def get_beneficiary(id: int, user = Depends(verify_token)):
    """Protected endpoint requiring authentication"""
    # Check authorization
    if user['role'] != 'admin' and user['beneficiary_id'] != id:
        raise HTTPException(status_code=403, detail="Access denied")
    
    return db.get_beneficiary(id)
```

**3. Rate Limiting:**
```python
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.util import get_remote_address
from slowapi.errors import RateLimitExceeded

limiter = Limiter(key_func=get_remote_address)
app.state.limiter = limiter
app.add_exception_handler(RateLimitExceeded, _rate_limit_exceeded_handler)

@app.post("/api/ocr/extract")
@limiter.limit("10/minute")  # Max 10 OCR requests per minute per IP
async def extract_document(request: Request, file: UploadFile):
    """Rate-limited OCR endpoint"""
    return await ocr_service.extract(file)
```

### Deployment Configuration

**Railway Configuration:**
```toml
# railway.toml
[build]
builder = "NIXPACKS"
buildCommand = "pip install -r requirements.txt && npm run build"

[deploy]
startCommand = "gunicorn -w 4 -k uvicorn.workers.UvicornWorker main:app"
healthcheckPath = "/health"
healthcheckTimeout = 30
restartPolicyType = "ON_FAILURE"
restartPolicyMaxRetries = 3

[[services]]
name = "api"
port = 8000

[[services]]
name = "scraper-worker"
command = "python -m scrapy crawl all"
schedule = "0 3 * * *"  # 3 AM daily
```

**Environment Variables:**
```bash
# .env.example
DATABASE_URL=sqlite:///./govtdoc.db
ENCRYPTION_KEY=<generate-with-fernet>
JWT_SECRET=<random-secret>
WHATSAPP_API_KEY=<twilio-or-gupshup>
SMS_API_KEY=<twilio-or-msg91>
SENTRY_DSN=<error-tracking>
RAILWAY_ENVIRONMENT=production
```

### Monitoring and Observability

**Health Check Endpoint:**
```python
@app.get("/health")
async def health_check():
    """Health check for Railway monitoring"""
    checks = {
        "database": await check_database(),
        "scraper": await check_last_scrape(),
        "notifications": await check_notification_queue(),
        "disk_space": check_disk_space()
    }
    
    all_healthy = all(checks.values())
    status_code = 200 if all_healthy else 503
    
    return JSONResponse(
        status_code=status_code,
        content={
            "status": "healthy" if all_healthy else "degraded",
            "checks": checks,
            "timestamp": datetime.utcnow().isoformat()
        }
    )
```

**Prometheus Metrics:**
```python
from prometheus_client import Counter, Histogram, Gauge
from prometheus_fastapi_instrumentator import Instrumentator

# Metrics
scrape_success_total = Counter('scrape_success_total', 'Total successful scrapes')
scrape_failure_total = Counter('scrape_failure_total', 'Total failed scrapes')
notification_sent_total = Counter('notification_sent_total', 'Total notifications sent', ['channel'])
ocr_duration_seconds = Histogram('ocr_duration_seconds', 'OCR processing time')
active_beneficiaries = Gauge('active_beneficiaries', 'Total active beneficiaries')

# Instrument FastAPI
Instrumentator().instrument(app).expose(app, endpoint="/metrics")
```

This design provides a comprehensive, production-ready architecture for the Telugu Government Scheme Assistant that addresses all 20 requirements with testable correctness properties, robust error handling, and scalability from pilot to statewide deployment.
