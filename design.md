System Design Document

System Overview
The system is a local media processing application designed to perform safe, conservative audio cleanup. It focuses on removing silence, leveling audio loudness, and reducing background noise without altering speech timing or quality.

The system avoids creative editing and prioritizes determinism, transparency, and safety.

Architecture
User → Web Interface → Backend Server → Audio Processing Engine → Output + Logs

Core Components
- Web Interface (HTML/CSS)
- Backend Server (Node.js + Express)
- Audio Processing Engine (FFmpeg)
- Local File Storage
- Logging Module

Processing Pipeline
1. File Upload
2. Audio Analysis
   - Silence detection
   - Loudness measurement
3. Safe Cleanup Decisions
4. Audio Processing
   - Silence removal
   - Loudness normalization
   - Noise reduction
5. Export cleaned file
6. Generate processing logs

Silence Removal Design
- Detect silence using audio amplitude thresholds
- Minimum silence duration enforced
- Natural pauses and breathing preserved
- Buffer zones added before and after cuts
- Smooth fades applied at cut points

Audio Leveling Design
- Two-pass loudness normalization
- Target loudness: -16 LUFS
- True peak limited to avoid clipping
- No compression unless absolutely necessary
- No speed or pitch changes

Background Noise Reduction Design
- Reduce only constant background noise
- Conservative noise reduction levels
- Preserve voice clarity and room tone
- Skip processing if noise profile is unclear

Logging & Transparency
Each processed file generates a log containing:
- Amount of silence removed
- Loudness before and after normalization
- Noise reduction applied (yes/no)
- Processing success or failure

Design Principles
- Safety over aggressiveness
- Deterministic processing
- Minimal intervention
- Predictable results
- Professional, natural output

Scalability Considerations
- Independent file processing
- Queue-based execution
- Suitable for multiple users
- Easy to extend with future features
