# 📋 FFWS Surakarta Dashboard — Project Information

Project metadata, stakeholders, specifications, and roadmap.

---

## 🏢 Project Details

### Project Name

FFWS Surakarta 24 — Flood Forecasting & Warning System Dashboard v3.1

### Objective

Real-time flood monitoring and forecasting for Surakarta City with emergency decision support.

---

## 👥 Stakeholders & Team

| Stakeholder | Role | Interest |
| --- | --- | --- |
| Disaster Management Office | Primary User | Early warning & evacuation decisions |
| Water Resources Agency | Data Provider | Rainfall, water level, gate status |
| City Government | Policy Maker | Strategic flood management |
| Emergency Services | Responder | Coordination & resource allocation |
| Public | End User | Information & warnings |

---

## 🌍 Geographic Coverage

### Primary Coverage Area

Surakarta City (Kota Surakarta)

- **Latitude**: -7.566° S
- **Longitude**: 110.825° E
- **Zip Codes**: 57xxx
- **Total Area**: ~44 km²
- **Population**: ~500,000+
- **Target Hazard**: Urban flooding

### Monitoring Stations (Typical)

- **TMA Stations**: 3-5 water level gauges
- **Rainfall Stations**: 4-6 rain gauges
- **Satellite Data**: PSAT coverage (Khyber Pakhtunkhwa region)

---

## 📊 Key Performance Indicators (KPIs)

### System Availability

- **Uptime Target**: 99.5% (operational hours)
- **Data Update Frequency**: Every 5-10 minutes
- **Alert Latency**: < 5 minutes from event to notification

### Prediction Accuracy

- **Target R²**: > 0.8 for rainfall modeling
- **RMSE Target**: < 15 mm for precipitation
- **Coverage**: Year-round forecasting

### Operational Metrics

- **False Alarm Rate**: < 10%
- **Detection Rate**: > 90% for critical events
- **Average Lead Time**: 2-6 hours for flood prediction

---

## 🔧 Technical Specifications

### Hardware Requirements (Users)

| Requirement | Specification |
| --- | --- |
| **Processor** | Modern CPU (2010+) |
| **RAM** | 2 GB minimum |
| **Storage** | 50 MB for application |
| **Network** | Broadband internet or LAN |
| **Display** | 1024×768 or higher resolution |

### Software Requirements

| Component | Requirement |
| --- | --- |
| **Operating System** | Windows, macOS, Linux |
| **Browser** | Chrome 90+, Firefox 88+, Safari 14+, Edge 90+ |
| **Data Source** | Google Sheets (public share) |
| **CDN Dependencies** | Chart.js, Leaflet, PapaParse |

### Data Storage & Retention

| Metric | Value |
| --- | --- |
| **GSheets Quota** | 10 million cells |
| **Typical Data Points** | 500-1000 per month |
| **Annual Retention** | All data (indefinite) |
| **Backup Strategy** | Manual Excel export (recommended) |

---

## 🎨 Design Specifications

### Color Palette

```css
Siaga 4 (Safe):       #22c55e  (Green)
Siaga 3 (Wary):       #eab308  (Yellow)
Siaga 2 (Alert):      #f97316  (Orange)
Siaga 1 (Critical):   #dc2626  (Red)
```

### Layout System

```text
Top Navigation:  64px fixed header
Main Grid:       10 panels in responsive layout
Side Panel:      Optional diagnostics view
Footer:          Last updated timestamp
```

### Typography

- **Font**: System font stack (Segoe UI, -apple-system, sans-serif)
- **Heading Size**: 24-32px (responsive)
- **Body Text**: 14-16px
- **Monospace**: Courier New (code blocks)

---

## 🚀 Deployment

### Current Deployment

- **Status**: Single-file deployment
- **Location**: C:\FINAL_FFWS_3\ok_ffws_3.1_index.html
- **Method**: Static HTML file (no server required)
- **Access**: Local filesystem or HTTP server

### Deployment Options

1. **Static File Server** — Apache, Nginx, etc
   - Copy HTML file to web root
   - No installation required

2. **Cloud Hosting** — GitHub Pages, Vercel, Netlify
   - Push HTML to repository
   - Auto-deploy from Git

3. **Local Network Share** — Windows Share, NFS
   - Share folder with network access
   - Access from any workstation

---

## 📋 Compliance & Standards

### Data Standards

- **Format**: CSV (comma-separated values)
- **Encoding**: UTF-8
- **Date Format**: ISO 8601 (YYYY-MM-DD)
- **Number Format**: IEEE 754 (floating-point)

### Accessibility

- **WCAG 2.1**: Level AA compliance (target)
- **Keyboard Navigation**: Full support
- **Screen Reader**: Basic support

### Security

- **Data Transfer**: HTTPS recommended (for cloud deployment)
- **Access Control**: None built-in (use web server auth)
- **Data Privacy**: No personal data collected

---

## 🛣️ Roadmap & Future Enhancements

### Version 3.1 (Current)

- ✅ Basic flood monitoring dashboard
- ✅ 10 visualization panels
- ✅ Google Sheets integration
- ✅ Real-time data updates
- ✅ Mobile-responsive design
- ✅ Emergency alert matrix

### Planned for 3.2

- 🔲 User authentication & roles
- 🔲 Manual data override capability
- 🔲 Advanced exporting (PDF, Excel)
- 🔲 Email/SMS alert notifications
- 🔲 Historical trend analysis tools

### Planned for 4.0

- 🔲 Database integration (PostgreSQL)
- 🔲 Real-time data APIs
- 🔲 Advanced forecasting ML models
- 🔲 Mobile app (iOS/Android)
- 🔲 Multi-location support
- 🔲 Offline data caching

### Under Consideration

- Machine learning flood prediction
- Integration with national flood warning system
- Real-time social media alerts
- Citizen reporting integration
- 3D flood simulation visualization

---

## 📞 Support & Contact

### For Operational Issues

- **Primary Contact**: Disaster Management Office
- **Escalation**: City Government IT Department
- **Emergency Line**: Emergency Services Dispatch

### For Technical Support

- **Developer Contact**: Development Team Lead
- **Documentation**: See INDEX.md
- **Issue Tracking**: (Optional GitHub Issues)

### For Feature Requests

- **Submit to**: Project Manager
- **Evaluation Criteria**: Impact, feasibility, timeline
- **Expected Timeline**: Next version planning cycle

---

## 📅 Version History

| Version | Release Date | Changes |
| --- | --- | --- |
| 3.1 | February 2026 | Current version with full features |
| 3.0 | 2025 | Initial public release |
| 2.0 | 2023 | Beta testing phase |
| 1.0 | 2021 | Development phase |

---

## 📚 Related Documentation

- [README.md](README.md) — Technical overview
- [USER_GUIDE.md](USER_GUIDE.md) — Operational manual
- [TECHNICAL_GUIDE.md](TECHNICAL_GUIDE.md) — Developer guide
- [QUICK_REFERENCE.md](QUICK_REFERENCE.md) — Cheat sheet
- [INDEX.md](INDEX.md) — Documentation hub

---

**Last Updated**: February 2026
**Current Version**: 3.1
**Status**: Operational
