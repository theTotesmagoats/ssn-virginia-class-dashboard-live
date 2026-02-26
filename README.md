# SSN Virginia-class Submarine Sonar Dashboard - Live Demo

## 🌐 Try the Live Dashboard Now!

### [👉 https://theTotesmagoats.github.io/ssn-virginia-class-dashboard/](https://theTotesmagoats.github.io/ssn-virginia-class-dashboard/)

---

## 🎯 What's New?

This version features **sonar pings slowed down by 75%** for a more realistic SSN experience:

- **Primary ping duration**: 350ms (was 100ms)  
- **Echo delays**: 1s, 1.8s, 3.2s, 4.8s, 7.2s (were 250ms, 450ms, 800ms, 1200ms, 1800ms)
- **Radar bleep**: 2.4s duration (was 600ms)

---

## 🛠️ Features Included

✅ Collision detection between contacts  
✅ Complete torpedo firing system with trajectory physics  
✅ Depth-based filtering that actually removes contacts above/below threshold  
✅ All button and control interactions working  
✅ Game states (patrol, combat, alert)  
✅ Realistic sonar echoes with Doppler effect  
✅ Ghost echo visualization  
✅ Contact trails and tracking  

---

## 📋 How to Use

1. **Open the dashboard** in your browser
2. **Enable audio** (click anywhere if prompted)
3. **Watch contacts on radar** - you'll hear slowed, realistic sonar pings when contacts are detected
4. **Try firing torpedoes** using the fire control panel
5. **Adjust filters** to see depth and range filtering in action

---

## 🔧 Technical Details

- **Slowed timing**: All audio effects use 4x longer durations (multiply original times by 4)
- **Depth filtering**: Contacts above your max depth filter are automatically removed
- **Collision system**: Real-time contact-to-contact collision detection with explosion effects
- **Torpedo physics**: Trajectory-based firing with reload timers

---

*Built with the authentic SSN Virginia-class aesthetic and realistic sonar simulation.*

## 📂 Repository Structure

This repository contains a live demo redirect to the main dashboard with slowed sonar pings. The actual implementation is in: [https://github.com/theTotesmagoats/ssn-virginia-class-dashboard](https://github.com/theTotesmagoats/ssn-virginia-class-dashboard)

---

*Last updated: 2026-02-26*