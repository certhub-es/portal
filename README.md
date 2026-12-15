# CertHub - Main Portal & Certification Roadmaps

<p align="center">
  <img src="./imgs/logo.svg" alt="CertHub Logo" width="160"/>
</p>

<p align="center">
  <a href="https://buymeacoffee.com/dibanezb">
    <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me A Coffee" height="42" width="150" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/CertHub-Certification_Portal-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white" alt="CertHub"/>
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React 19"/>
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite"/>
  <img src="https://img.shields.io/badge/AWS_Cloudscape-Design_System-FF9900?style=for-the-badge&logo=amazon-aws&logoColor=white" alt="Cloudscape"/>
</p>

Main portal and official interactive roadmap catalog for **CertHub** ([certhub.es](https://certhub.es)), serving as the centralized gateway to cloud certification campuses (AWS, Cloud AI, Security, DevOps).

---

## Highlights

- **Certification Roadmaps:** Structured career pathways from Foundational to Specialty level.
- **Campus Hub Gateway:** Direct navigation and single-sign-on entry to individual exam study campuses.
- **Enterprise UI:** Designed with AWS Cloudscape components for clean layout, responsive grids, and instant search filtering.
- **Edge CDN Delivery:** Optimized static delivery via Amazon CloudFront and S3.

---

## Campus Architecture & Security Standards (Zero-Trust Exam Gate)

All certification subpages hosted under CertHub (e.g., `/aws/solutions-architect-associate/`, `/aws/ai-practitioner/`, and future certifications) adhere to a **Zero-Trust Serverless Delivery Model** to protect exam questions from source-code inspection, DevTools extraction, and client-side bundle leaks.

### 1. Security & Infrastructure Architecture

```
User (Browser) 
   │
   ├── 1. Accesses Campus Tab ("Exámenes de Práctica")
   ├── 2. Prompted for monthly 20-character key (ExamAccessGate)
   │
   ▼
AWS Lambda Function URL (certhub-verify-password)
   │
   ├── 3. Validates key against AWS SSM Parameter Store (/certhub/exams-password)
   │
   ├── [Invalid Key] ──> Returns { valid: false } (0 questions returned)
   │
   └── [Valid Key] ────> Fetches <examId>.json from Private S3 Vault
                          (s3://certhub-exams-vault-261773368721 - Block Public Access: ON)
                          Returns { valid: true, exams: [...] }
                          Cached in client sessionStorage for active session
```

- **Zero-Bundle Policy:** Practice exam questions must **never** be imported statically in client code or bundled by Vite (`dist/assets/*.js` contains 0 questions).
- **Automated Key Rotation:** An EventBridge rule triggers `certhub-rotate-password` on the 1st of every month at 08:00 UTC. The Lambda updates SSM and sends the new 20-character key to the administrator via Amazon SES (`seguridad@certhub.es`) with DKIM/SPF/DMARC authentication.
- **Cost:** Strictly 0.00 €/month (runs completely within AWS Free Tier).

---

### 2. Standard Checklist for New Campus Subpages

When adding a new certification campus (e.g., `aws-developer-associate`, `aws-sysops-administrator`, `hashicorp-terraform`), follow these standardized steps:

#### Step 1: Upload Exam JSON to Private S3 Vault
Format the questions array as JSON and upload to the private S3 vault using the designated `examId`:
```bash
aws s3 cp <examId>.json s3://certhub-exams-vault-261773368721/<examId>.json
```

#### Step 2: Integrate `ExamAccessGate.jsx`
Place `ExamAccessGate.jsx` into `src/` and wrap the exam simulator component in `App.jsx`:
```jsx
import ExamAccessGate from './ExamAccessGate';
import ExamSelector from './ExamSelector';

// In App.jsx under the quiz / exams tab:
{activeTab === 'quiz' && (
  <div style={{ maxWidth: '1200px', margin: '0 auto', padding: '24px 20px' }}>
    <ExamAccessGate examId="<examId>">
      <ExamSelector />
    </ExamAccessGate>
  </div>
)}
```

#### Step 3: Configure Component to Consume Dynamic Exams
In `src/ExamSelector.jsx`, accept the `exams` prop injected by `ExamAccessGate`:
```jsx
import { ALL_EXAMS as fallbackExams } from './examsData';

export default function ExamSelector({ exams: propExams }) {
  const ALL_EXAMS = propExams && propExams.length > 0 ? propExams : fallbackExams;
  // ...
```

#### Step 4: Neutralize Static Bundle Import
In `src/examsData.js`, export an empty array so Vite omits question data from the production bundle:
```javascript
// Zero-Bundle Architecture: Questions are fetched on-demand from the S3 vault upon key verification.
export const ALL_EXAMS = [];
```

#### Step 5: UI & Copy Standards
The access gate must strictly follow CertHub brand guidelines:
- **No lock icons or redundant banners** (no `🔒`, no *"Simulador Oficial..."* or *"← Volver..."*).
- **Footer message:** *"Las claves son dinámicas y se actualizan automáticamente el día 1 de cada mes."*
- **Call-to-Action:** Prominent button linking to Daniel Ibáñez's LinkedIn:
  `[ Solicitar en LinkedIn ↗ ]` (`https://www.linkedin.com/in/danielibabet/`).

#### Step 6: Deployment & Cache Invalidation
Standard `package.json` deploy script for S3 synchronization and CloudFront edge invalidation:
```json
"scripts": {
  "build": "vite build",
  "deploy": "vite build && aws s3 sync dist/ s3://certhub-portal/<path>/ --delete && aws cloudfront create-invalidation --distribution-id EWFKMUPN8D7A2 --paths \"/<path>/*\""
}
```

---

### 3. Active Campus Registry

| Campus Subpage | Path | Vault Resource | Exam Count / Questions |
| :--- | :--- | :--- | :--- |
| **AWS Solutions Architect Associate (SAA-C03)** | `/aws/solutions-architect-associate/` | `solutions-architect-associate.json` | 7 Exams / 414 Questions |
| **AWS AI Practitioner (AIF-C01)** | `/aws/ai-practitioner/` | `ai-practitioner.json` | 6 Exams / 280 Questions |
| **GitHub Actions (GH-200)** | `/github/actions/` | `github-actions.json` | MindMap + YAML Lab + 90 Flashcards (Exams pending) |

---

## Support & Organization

- **Organization:** [CertHub (certhub-es)](https://github.com/certhub-es)
- **Lead Developer:** Daniel Ibáñez - [@danielibabet](https://github.com/danielibabet)
