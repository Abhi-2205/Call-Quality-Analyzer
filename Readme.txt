# Call Quality Analyzer

This Colab notebook analyzes a sales call and returns:
- Talk-time ratio (per speaker)
- Number of questions
- Longest monologue
- Call sentiment (positive/negative/neutral)
- One actionable insight

### How to Run
1. Open in Google Colab.
2. Run cells in order.
3. Results are saved in `call_analysis.json`.

### Approach
- Used VAD (WebRTC) + KMeans clustering for diarization.
- VOSK offline model for transcription.
- VADER for sentiment.
- Heuristic rules for questions & rep vs customer identification.
