# 🎵 MoodMapper — 10-Day Hackathon Plan & Extended Roadmap

**Last updated:** 2025-09-30  
**Hackathon target completion:** 2025-10-10  
**FNB App of the Year submission deadline:** 2025-10-24

---

## 📑 Table of Contents

- [Overview](#overview)
- [Goals](#goals)
- [Success Criteria](#success-criteria)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [MVP Features](#mvp-features)
- [10-Day Implementation Plan](#10-day-implementation-plan)
- [Code Snippets](#code-snippets)
- [Testing & Quality](#testing--quality)
- [CI/CD Workflows](#cicd-workflows)
- [Demo Script](#demo-script)
- [Judging Criteria Mapping](#judging-criteria-mapping)
- [Risk Mitigation](#risk-mitigation)
- [Post-Hackathon Roadmap](#post-hackathon-roadmap)
- [Delivery Checklist](#delivery-checklist)
- [Quick Reference](#quick-reference)

---

## Overview

This document provides an **actionable 10-day MVP implementation plan** for **MoodMapper**, transforming the concept into a shippable product for the **Gloo AI hackathon**, with a follow-up expansion plan for the **FNB App of the Year** competition.

**MoodMapper** is a voice+text mood logging application that uses AI to analyze emotional states, provide personalized recommendations, and generate mood-appropriate music playlists.

### Key Innovation

Voice-first interaction combined with real-time AI analysis and instant musical response creates an effortless mood tracking experience that users actually want to engage with daily.

---

## Goals

### Primary Objectives

1. **Ship a working voice+text mood logging app** (Flutter mobile) featuring:
   - Mood ingestion via text and voice input
   - OpenAI-based mood analysis with actionable recommendations
   - Live voice interaction using LiveKit streaming
   - Basic music player for mood-based playlists
   - Simple analytics dashboard showing recent entries

2. **Deploy backend** to Azure Functions (Python) with CosmosDB persistence

3. **Implement CI/CD** using GitHub Actions for automated deployment

4. **Deliver compelling demo** highlighting novelty, technical execution, and user experience

---

## Success Criteria

### Hackathon Winning Signals

| Criterion | Target |
|-----------|--------|
| **Demo Quality** | Clear voice-first interaction + mood-to-music workflow |
| **Real-time Value** | Immediate AI feedback with recommendations + playlist |
| **Deployment** | Stable, accessible deployment for judge testing |
| **UX Design** | Elegant Figma → Flutter implementation |
| **Wow Factor** | Judges say "I want this now" |

### Judging Alignment

| Criterion | Our Strength | Evidence |
|-----------|--------------|----------|
| **Novelty & Idea** | Voice-first mood + music loop | Unique UX not seen in competitors |
| **Technical Complexity** | LiveKit + OpenAI pipeline | Real-time streaming architecture |
| **Execution** | Working end-to-end demo | All features functional |
| **Design & UX** | Clean, intuitive flows | Polished prototype screens |
| **Impact** | Mental wellness value | Clear user benefit story |

---

## Architecture

### System Design

```
┌────────────────────────────────────────────────────────────────┐
│                     Flutter Mobile App                          │
│               (Voice + Text Input Interface)                    │
└──────────────┬──────────────────────────────┬───────────────────┘
               │                              │
               │ WebSocket/HTTP               │ HTTP
               │                              │
               ▼                              ▼
    ┌──────────────────┐         ┌─────────────────────────────┐
    │    LiveKit       │         │   Azure Function APIs       │
    │ (Voice Streaming)│         │   - MoodIngest              │
    └────────┬─────────┘         │   - GeneratePlaylist        │
             │                   │   - GetMoodHistory          │
             ▼                   │   - GetMoodStats            │
    ┌──────────────────┐         └──────────┬──────────────────┘
    │  LiveKit Python  │                    │
    │  Agent           │                    ├─► OpenAI API
    │  (Transcribe +   │                    │   (GPT-4, Whisper)
    │   Forward)       │                    │
    └──────────────────┘                    ├─► CosmosDB
                                            │   (Mood Records)
                                            │
                                            └─► Music Sources
                                                (Placeholder URLs)
```

### Data Flow

**Voice Input Path:**
```
User speaks → Flutter captures → LiveKit streams → 
Python agent transcribes (Whisper) → MoodIngest API → 
OpenAI analyzes → Playlist generated → Response to UI
```

**Text Input Path:**
```
User types → Flutter POST → MoodIngest API → 
OpenAI analyzes → Playlist generated → Response to UI
```

---

## Technology Stack

### Frontend

| Component | Technology | Version | Justification |
|-----------|-----------|---------|---------------|
| Framework | Flutter | 3.10+ | Single codebase, fast iteration |
| Audio Playback | `just_audio` | Latest | Robust, well-maintained |
| Voice Streaming | `livekit_client` | Latest | Real-time audio capability |
| HTTP Client | `http` | Latest | Standard Flutter networking |
| State Management | Provider | Latest | Simple, scalable |
| Charts | `fl_chart` | Latest | Clean visualizations |

### Backend

| Component | Technology | Version | Justification |
|-----------|-----------|---------|---------------|
| Compute | Azure Functions | Python 3.10 | Serverless, auto-scaling |
| Database | CosmosDB | SQL API | Global distribution, JSON-native |
| Voice Infrastructure | LiveKit | Latest | Production-ready streaming |
| AI Analysis | OpenAI API | GPT-4 | Best language understanding |
| Transcription | OpenAI Whisper | Latest | Accurate speech-to-text |

### DevOps

| Component | Technology |
|-----------|-----------|
| Version Control | GitHub |
| CI/CD | GitHub Actions |
| Infrastructure as Code | Terraform |
| Monitoring | Azure Application Insights |

---

## MVP Features

### Must-Have Features (Priority 1)

#### 1. Text Mood Logging
- Simple text input form (500 char limit)
- Submit button with loading state
- Immediate AI response display
- Character counter

#### 2. Voice Mood Logging
- Tap-to-speak button
- Live transcription display
- Visual feedback (animated mic icon)
- Same analysis path as text

#### 3. AI Mood Analysis
**Output Format:**
```json
{
  "label": "anxious",
  "summary": "User expressing concern about upcoming event",
  "recommendation": "Try a 5-minute breathing exercise before the presentation",
  "confidence": 8,
  "themes": ["stress", "anticipation", "preparation"]
}
```

#### 4. Mood-Based Playlist
- AI-generated 5-song list
- Each song: title, artist, URL, reason
- Genre-appropriate to mood
- Placeholder URLs for hackathon

#### 5. Music Player
- Play/pause controls
- Progress bar with time display
- Skip forward/backward
- Current track display
- Auto-advance to next track
- Shuffle option

#### 6. Dashboard
- Recent entries (last 10 moods)
- Mood timeline (line chart)
- Tap to expand full details
- Replay playlist option
- Summary stats (most common moods)

#### 7. Basic Authentication
- Anonymous mode (default for hackathon)
- Optional: Email + password
- User ID stored locally

#### 8. CI/CD Pipeline
- Automated tests on PR
- Deploy to staging on `dev` merge
- Deploy to production on `main` merge
- Automated rollback on failure

#### 9. Demo Materials
- 3-minute live demo script
- 2-minute backup video
- 5-slide pitch deck
- One-pager for judges

### Stretch Features (Priority 2)

- Personalization engine using embeddings
- TTS responses for recommendations
- Push notifications for daily check-ins
- User profiles with preferences
- A/B testing for prompt variants
- Offline mode with queue
- Social features (share playlists)

---

## 10-Day Implementation Plan

### Day 0 (Sept 30) — Kickoff & Setup

**Time:** 4 hours  
**Status:** 🔴 Not Started

#### Tasks
- [ ] Create GitHub repository with README
- [ ] Setup branch protection (main, dev, hackathon-mvp)
- [ ] Create Azure resource group
- [ ] Provision CosmosDB instance
- [ ] Create Function App placeholder
- [ ] Obtain LiveKit credentials
- [ ] Create Figma wireframes (4 screens)
- [ ] Team kickoff meeting + role assignment

#### Commands

```bash
# Initialize repository
git init moodmapper
cd moodmapper
git checkout -b main
git checkout -b dev
git checkout -b hackathon-mvp

# Azure resource setup
az group create --name moodmapper-rg --location eastus

# Create CosmosDB account
az cosmosdb create \
  --name moodmapper-cosmos \
  --resource-group moodmapper-rg \
  --default-consistency-level Session

# Create database and container
az cosmosdb sql database create \
  --account-name moodmapper-cosmos \
  --resource-group moodmapper-rg \
  --name moodmapper

az cosmosdb sql container create \
  --account-name moodmapper-cosmos \
  --database-name moodmapper \
  --resource-group moodmapper-rg \
  --name moods \
  --partition-key-path "/user_id"

# Create Function App
az functionapp create \
  --resource-group moodmapper-rg \
  --consumption-plan-location eastus \
  --runtime python \
  --runtime-version 3.10 \
  --functions-version 4 \
  --name moodmapper-api \
  --storage-account moodmapperstorage
```

#### Deliverables
- Repository structure initialized
- Azure resources provisioned and accessible
- Figma prototype shared with team
- Team roster with clear responsibilities

---

### Day 1 (Oct 1) — Backend Scaffolding

**Time:** 6-8 hours  
**Status:** 🔴 Not Started

#### Tasks
- [ ] Initialize Azure Functions project
- [ ] Create `MoodIngest` HTTP trigger
- [ ] Setup OpenAI client module
- [ ] Configure CosmosDB connection
- [ ] Write unit tests for ingest endpoint
- [ ] Setup local dev environment

#### Project Structure

```
backend/
├── MoodIngest/
│   ├── __init__.py
│   └── function.json
├── GeneratePlaylist/
│   ├── __init__.py
│   └── function.json
├── GetMoodHistory/
│   ├── __init__.py
│   └── function.json
├── GetMoodStats/
│   ├── __init__.py
│   └── function.json
├── shared/
│   ├── __init__.py
│   ├── openai_client.py
│   ├── cosmos_client.py
│   ├── livekit_agent.py
│   └── models.py
├── tests/
│   ├── __init__.py
│   ├── test_mood_ingest.py
│   ├── test_playlist.py
│   └── test_cosmos.py
├── .funcignore
├── host.json
├── local.settings.json
├── requirements.txt
└── README.md
```

#### Code: OpenAI Client (`shared/openai_client.py`)

```python
"""
OpenAI client for mood analysis and playlist generation.
"""
import os
import json
import logging
from typing import Dict, Any, List, Optional
import openai

openai.api_key = os.getenv("OPENAI_API_KEY")
logger = logging.getLogger(__name__)


class MoodAnalyzer:
    """Handles all OpenAI interactions for mood analysis."""
    
    SYSTEM_PROMPT = """You are MoodMapper AI, an empathetic assistant specialized in emotional intelligence.
Your role is to analyze mood entries and provide supportive, actionable guidance.
Always respond with valid JSON only, no additional text."""
    
    @staticmethod
    def analyze_mood(text: str, user_history: Optional[List[Dict]] = None) -> Dict[str, Any]:
        """
        Analyze mood from text input.
        
        Args:
            text: User's mood entry (max 1000 chars)
            user_history: Optional list of previous moods for context
            
        Returns:
            Dict with keys: label, summary, recommendation, confidence, themes
            
        Raises:
            ValueError: If text is empty or too long
            Exception: If OpenAI API call fails
        """
        if not text or len(text.strip()) == 0:
            raise ValueError("Mood text cannot be empty")
        
        if len(text) > 1000:
            raise ValueError("Mood text exceeds 1000 character limit")
        
        # Build context from history
        context = ""
        if user_history:
            recent = user_history[-3:]  # Last 3 entries
            context = f"\n\nRecent mood history: {json.dumps(recent)}"
        
        user_prompt = f"""Analyze this mood entry and return ONLY a JSON object:

{{
  "label": "one-word emotion (e.g., anxious, joyful, melancholic)",
  "summary": "one-sentence interpretation of emotional state",
  "recommendation": "one actionable suggestion (max 25 words)",
  "confidence": confidence level 1-10,
  "themes": ["theme1", "theme2", "theme3"] // max 3 emotional themes
}}

User entry: "{text}"{context}

Return ONLY the JSON object, no additional text."""

        try:
            response = openai.ChatCompletion.create(
                model="gpt-4",
                messages=[
                    {"role": "system", "content": MoodAnalyzer.SYSTEM_PROMPT},
                    {"role": "user", "content": user_prompt}
                ],
                max_tokens=300,
                temperature=0.7,
                response_format={"type": "json_object"}  # Ensure JSON output
            )
            
            content = response["choices"][0]["message"]["content"]
            result = json.loads(content)
            
            # Validate required fields
            required = ["label", "summary", "recommendation", "confidence", "themes"]
            if not all(k in result for k in required):
                logger.error(f"Missing required fields in AI response: {result}")
                return MoodAnalyzer._fallback_response()
            
            # Validate types
            if not isinstance(result["confidence"], int) or not (1 <= result["confidence"] <= 10):
                result["confidence"] = 5
            
            if not isinstance(result["themes"], list) or len(result["themes"]) == 0:
                result["themes"] = ["neutral"]
            
            logger.info(f"Mood analyzed: {result['label']} (confidence: {result['confidence']})")
            return result
            
        except json.JSONDecodeError as e:
            logger.error(f"JSON parse error: {e}")
            return MoodAnalyzer._fallback_response()
        except openai.error.OpenAIError as e:
            logger.error(f"OpenAI API error: {e}")
            return MoodAnalyzer._fallback_response()
        except Exception as e:
            logger.error(f"Unexpected error in mood analysis: {e}")
            return MoodAnalyzer._fallback_response()
    
    @staticmethod
    def generate_playlist(mood_label: str, mood_summary: str, themes: List[str]) -> List[Dict[str, str]]:
        """
        Generate mood-appropriate playlist.
        
        Args:
            mood_label: Primary emotion (e.g., "anxious")
            mood_summary: Context about mood
            themes: List of emotional themes
            
        Returns:
            List of 5 song dicts with title, artist, url, reason
        """
        themes_str = ', '.join(themes[:3])  # Max 3 themes
        
        prompt = f"""You are a music curator. Create a 5-song playlist for this emotional state:

Mood: {mood_label}
Context: {mood_summary}
Themes: {themes_str}

Return ONLY a JSON array of 5 songs:
[
  {{
    "title": "Song Title",
    "artist": "Artist Name",
    "url": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3",
    "reason": "Brief explanation why this song fits (max 15 words)"
  }}
]

Guidelines:
- Choose songs that either match or therapeutically complement the mood
- Use real, well-known song titles and artists
- For URLs, use placeholder: https://www.soundhelix.com/examples/mp3/SoundHelix-Song-[1-16].mp3
- Vary the song numbers in URLs (1-16)

Return ONLY the JSON array, no additional text."""

        try:
            response = openai.ChatCompletion.create(
                model="gpt-4",
                messages=[{"role": "user", "content": prompt}],
                max_tokens=600,
                temperature=0.9,  # Higher creativity for music
                response_format={"type": "json_object"}
            )
            
            content = response["choices"][0]["message"]["content"]
            parsed = json.loads(content)
            
            # Handle if wrapped in object
            playlist = parsed if isinstance(parsed, list) else parsed.get("playlist", [])
            
            # Validate each song
            validated_playlist = []
            for song in playlist[:5]:  # Max 5 songs
                if all(k in song for k in ["title", "artist", "url", "reason"]):
                    validated_playlist.append(song)
            
            if len(validated_playlist) < 5:
                logger.warning(f"Only {len(validated_playlist)} valid songs generated")
                # Pad with fallback if needed
                while len(validated_playlist) < 5:
                    validated_playlist.extend(MoodAnalyzer._fallback_playlist())
                validated_playlist = validated_playlist[:5]
            
            logger.info(f"Generated playlist with {len(validated_playlist)} songs")
            return validated_playlist
            
        except Exception as e:
            logger.error(f"Playlist generation error: {e}")
            return MoodAnalyzer._fallback_playlist()
    
    @staticmethod
    def _fallback_response() -> Dict[str, Any]:
        """Fallback response when API fails."""
        return {
            "label": "neutral",
            "summary": "Unable to analyze mood at this time. Please try again.",
            "recommendation": "Take a moment to reflect on how you're feeling.",
            "confidence": 0,
            "themes": ["uncertain"]
        }
    
    @staticmethod
    def _fallback_playlist() -> List[Dict[str, str]]:
        """Fallback playlist when generation fails."""
        return [
            {
                "title": "Calm Piano",
                "artist": "Various Artists",
                "url": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3",
                "reason": "Gentle instrumental for relaxation"
            },
            {
                "title": "Peaceful Strings",
                "artist": "Various Artists",
                "url": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-2.mp3",
                "reason": "Soothing classical melody"
            },
            {
                "title": "Nature Sounds",
                "artist": "Various Artists",
                "url": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-3.mp3",
                "reason": "Calming ambient soundscape"
            },
            {
                "title": "Soft Guitar",
                "artist": "Various Artists",
                "url": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-4.mp3",
                "reason": "Mellow acoustic tunes"
            },
            {
                "title": "Ocean Waves",
                "artist": "Various Artists",
                "url": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-5.mp3",
                "reason": "Peaceful natural sounds"
            }
        ]
```

#### Code: CosmosDB Client (`shared/cosmos_client.py`)

```python
"""
CosmosDB client for mood data persistence.
"""
import os
import logging
import uuid
from datetime import datetime
from typing import List, Dict, Any, Optional
from azure.cosmos import CosmosClient, exceptions, PartitionKey

logger = logging.getLogger(__name__)


class MoodDatabase:
    """Handles all CosmosDB operations for mood data."""
    
    def __init__(self):
        """Initialize CosmosDB client and connect to database."""
        endpoint = os.getenv("COSMOS_ENDPOINT")
        key = os.getenv("COSMOS_KEY")
        
        if not endpoint or not key:
            raise ValueError("COSMOS_ENDPOINT and COSMOS_KEY must be set in environment")
        
        try:
            self.client = CosmosClient(endpoint, key)
            self.database = self.client.get_database_client("moodmapper")
            self.container = self.database.get_container_client("moods")
            logger.info("Successfully connected to CosmosDB")
        except exceptions.CosmosHttpResponseError as e:
            logger.error(f"Failed to connect to CosmosDB: {e}")
            raise
    
    def create_mood_entry(
        self,
        user_id: str,
        text: str,
        analysis: Dict[str, Any],
        playlist: List[Dict[str, str]],
        source: str = "text"
    ) -> Dict[str, Any]:
        """
        Store new mood entry in database.
        
        Args:
            user_id: Unique user identifier
            text: Original mood text
            analysis: AI analysis result
            playlist: Generated playlist
            source: Input method ("text" or "voice")
            
        Returns:
            Created mood document with id and timestamp
            
        Raises:
            CosmosHttpResponseError: If database operation fails
        """
        mood_doc = {
            "id": str(uuid.uuid4()),
            "user_id": user_id,
            "text": text,
            "timestamp": datetime.utcnow().isoformat(),
            "analysis": analysis,
            "playlist": playlist,
            "source": source,
            "version": "1.0"
        }
        
        try:
            created = self.container.create_item(body=mood_doc)
            logger.info(f"Mood entry created: {created['id']} for user {user_id}")
            return created
        except exceptions.CosmosHttpResponseError as e:
            logger.error(f"Failed to create mood entry: {e}")
            raise
    
    def get_user_history(
        self,
        user_id: str,
        limit: int = 50,
        offset: int = 0
    ) -> List[Dict[str, Any]]:
        """
        Fetch user's mood history, most recent first.
        
        Args:
            user_id: User identifier
            limit: Maximum number of entries to return
            offset: Number of entries to skip
            
        Returns:
            List of mood documents
        """
        query = """
        SELECT * FROM c 
        WHERE c.user_id = @user_id 
        ORDER BY c.timestamp DESC
        OFFSET @offset LIMIT @limit
        """
        
        parameters = [
            {"name": "@user_id", "value": user_id},
            {"name": "@offset", "value": offset},
            {"name": "@limit", "value": limit}
        ]
        
        try:
            items = list(self.container.query_items(
                query=query,
                parameters=parameters,
                enable_cross_partition_query=True
            ))
            
            logger.info(f"Retrieved {len(items)} mood entries for user {user_id}")
            return items
            
        except exceptions.CosmosHttpResponseError as e:
            logger.error(f"Failed to query mood history: {e}")
            return []
    
    def get_mood_by_id(
        self,
        mood_id: str,
        user_id: str
    ) -> Optional[Dict[str, Any]]:
        """
        Get specific mood entry by ID.
        
        Args:
            mood_id: Mood entry identifier
            user_id: User identifier (partition key)
            
        Returns:
            Mood document or None if not found
        """
        try:
            item = self.container.read_item(
                item=mood_id,
                partition_key=user_id
            )
            return item
        except exceptions.CosmosResourceNotFoundError:
            logger.warning(f"Mood {mood_id} not found for user {user_id}")
            return None
        except exceptions.CosmosHttpResponseError as e:
            logger.error(f"Error reading mood: {e}")
            return None
    
    def get_mood_stats(
        self,
        user_id: str,
        days: int = 7
    ) -> Dict[str, Any]:
        """
        Calculate mood statistics for user over specified period.
        
        Args:
            user_id: User identifier
            days: Number of days to analyze
            
        Returns:
            Dict with stats: total_entries, most_common_moods, avg_confidence
        """
        from datetime import timedelta
        from collections import Counter
        
        cutoff = (datetime.utcnow() - timedelta(days=days)).isoformat()
        
        query = """
        SELECT c.analysis.label as label, c.analysis.confidence as confidence 
        FROM c 
        WHERE c.user_id = @user_id AND c.timestamp >= @cutoff
        """
        
        parameters = [
            {"name": "@user_id", "value": user_id},
            {"name": "@cutoff", "value": cutoff}
        ]
        
        try:
            items = list(self.container.query_items(
                query=query,
                parameters=parameters,
                enable_cross_partition_query=True
            ))
            
            if not items:
                return {
                    "total_entries": 0,
                    "most_common_moods": [],
                    "avg_confidence": 0,
                    "period_days": days
                }
            
            labels = [item["label"] for item in items]
            confidences = [item.get("confidence", 5) for item in items]
            
            most_common = Counter(labels).most_common(3)
            
            stats = {
                "total_entries": len(items),
                "most_common_moods": [
                    {"mood": mood, "count": count} 
                    for mood, count in most_common
                ],
                "avg_confidence": round(sum(confidences) / len(confidences), 1),
                "period_days": days
            }
            
            logger.info(f"Stats calculated for user {user_id}: {stats['total_entries']} entries")
            return stats
            
        except exceptions.CosmosHttpResponseError as e:
            logger.error(f"Stats query error: {e}")
            return {"error": str(e), "period_days": days}
```

#### Code: Mood Ingest Function (`MoodIngest/__init__.py`)

```python
"""
Azure Function: Mood Ingest
HTTP trigger for processing mood entries (text or voice transcription).
"""
import logging
import json
import sys
import os
from typing import Dict, Any
import azure.functions as func

# Add parent directory to path for imports
sys.path.append(os.path.dirname(os.path.dirname(__file__)))

from shared.openai_client import MoodAnalyzer
from shared.cosmos_client import MoodDatabase

logger = logging.getLogger(__name__)


def validate_request(body: Dict[str, Any]) -> tuple[bool, str]:
    """
    Validate incoming request body.
    
    Returns:
        Tuple of (is_valid, error_message)
    """
    if "text" not in body:
        return False, "Missing required field: 'text'"
    
    text = body["text"].strip()
    if not text:
        return False, "Field 'text' cannot be empty"
    
    if len(text) > 1000:
        return False, "Text exceeds 1000 character limit"
    
    return True, ""


def main(req: func.HttpRequest) -> func.HttpResponse:
    """
    HTTP trigger for mood ingestion.
    
    Expected JSON body:
    {
        "text": "mood entry text",
        "user_id": "user123",  # optional, defaults to "anonymous"
        "include_history": true,  # optional, defaults to false
        "source": "text"  # optional, "text" or "voice"
    }
    
    Returns:
    {
        "success": true,
        "mood_id": "uuid",
        "analysis": {...},
        "playlist": [...],
        "timestamp": "ISO8601"
    }
    """
    logger.info("MoodIngest function triggered")
    
    # Parse request body
    try:
        req_body = req.get_json()
    except ValueError:
        logger.warning("Invalid JSON in request body")
        return func.HttpResponse(
            json.dumps({"error": "Invalid JSON in request body"}),
            status_code=400,
            mimetype="application/json"
        )
    
    # Validate request
    is_valid, error_msg = validate_request(req_body)
    if not is_valid:
        logger.warning(f"Request validation failed: {error_msg}")
        return func.HttpResponse(
            json.dumps({"error": error_msg}),
            status_code=400,
            mimetype="application/json"
        )
    
    # Extract parameters
    text = req_body["text"].strip()
    user_id = req_body.get("user_id", "anonymous")
    include_history = req_body.get("include_history", False)
    source = req_body.get("source", "text")
    
    try:
        # Initialize clients
        analyzer = MoodAnalyzer()
        db = MoodDatabase()
        
        # Get user history if requested
        history = None
        if include_history:
            history_docs = db.get_user_history(user_id, limit=5)
            history = [
                {
                    "label": doc["analysis"]["label"],
                    "timestamp": doc["timestamp"]
                }
                for doc in history_docs
            ]
            logger.info(f"Retrieved {len(history)} historical entries for context")
        
        # Analyze mood with AI
        logger.info(f"Analyzing mood for user {user_id}")
        analysis = analyzer.analyze_mood(text, user_history=history)
        
        # Generate playlist based on mood
        logger.info(f"Generating playlist for mood: {analysis['label']}")
        playlist = analyzer.generate_playlist(
            mood_label=analysis["label"],
            mood_summary=analysis["summary"],
            themes=analysis.get("themes", [])
        )
        
        # Store in database
        logger.info(f"Storing mood entry in database")
        mood_doc = db.create_mood_entry(
            user_id=user_id,
            text=text,
            analysis=analysis,
            playlist=playlist,
            source=source
        )
        
        # Build response
        response_data = {
            "success": True,
            "mood_id": mood_doc["id"],
            "analysis": analysis,
            "playlist": playlist,
            "timestamp": mood_doc["timestamp"]
        }
        
        logger.info(f"Successfully processed mood entry {mood_doc['id']}")
        
        return func.HttpResponse(
            json.dumps(response_data),
            status_code=200,
            mimetype="application/json"
        )
        
    except ValueError as e:
        logger.error(f"Validation error: {e}")
        return func.HttpResponse(
            json.dumps({"error": str(e)}),
            status_code=400,
            mimetype="application/json"
        )
    except Exception as e:
        logger.error(f"Internal error processing mood: {str(e)}", exc_info=True)
        return func.HttpResponse(
            json.dumps({
                "error": "Internal server error",
                "details": "An unexpected error occurred while processing your mood"
            }),
            status_code=500,
            mimetype="application/json"
        )
```

#### Code: Unit Tests (`tests/test_mood_ingest.py`)

```python
"""
Unit tests for mood ingest functionality.
"""
import unittest
import json
from unittest.mock import patch, MagicMock
import sys
import os

sys.path.append(os.path.dirname(os.path.dirname(__file__)))

from MoodIngest import main, validate_request
from shared.openai_client import MoodAnalyzer
import azure.functions as func


class TestValidateRequest(unittest.TestCase):
    """Test request validation logic."""
    
    def test_valid_request(self):
        """Test that valid request passes validation."""
        body = {"text": "I feel happy today"}
        is_valid, error = validate_request(body)
        self.assertTrue(is_valid)
        self.assertEqual(error, "")
    
    def test_missing_text_field(self):
        """Test that missing text field fails validation."""
        body = {"user_id": "test123"}
        is_valid, error = validate_request(body)
        self.assertFalse(is_valid)
        self.assertIn("Missing required field", error)
    
    def test_empty_text(self):
        """Test that empty text fails validation."""
        body = {"text": "   "}
        is_valid, error = validate_request(body)
        self.assertFalse(is_valid)
        self.assertIn("cannot be empty", error)
    
    def test_text_too_long(self):
        """Test that text over 1000 chars fails validation."""
        body = {"text": "a" * 1001}
        is_valid, error = validate_request(body)
        self.assertFalse(is_valid)
        self.assertIn("exceeds 1000", error)


class TestMoodAnalyzer(unittest.TestCase):
    """Test OpenAI mood analysis functionality."""
    
    @patch('shared.openai_client.openai.ChatCompletion.create')
    def test_analyze_mood_success(self, mock_openai):
        """Test successful mood analysis."""
        mock_openai.return_value = {
            "choices": [{
                "message": {
                    "content": json.dumps({
                        "label": "happy",
                        "summary": "User is feeling positive and energetic",
                        "recommendation": "Keep up the great energy with outdoor activities",
                        "confidence": 8,
                        "themes": ["joy", "energy", "optimism"]
                    })
                }
            }]
        }
        
        analyzer = MoodAnalyzer()
        result = analyzer.analyze_mood("I feel amazing today!")
        
        self.assertEqual(result["label"], "happy")
        self.assertIn("positive", result["summary"].lower())
        self.assertGreater(result["confidence"], 0)
        self.assertIsInstance(result["themes"], list)
        self.assertGreater(len(result["themes"]), 0)
    
    @patch('shared.openai_client.openai.ChatCompletion.create')
    def test_analyze_mood_with_history(self, mock_openai):
        """Test mood analysis with user history context."""
        mock_openai.return_value = {
            "choices": [{
                "message": {
                    "content": json.dumps({
                        "label": "improving",
                        "summary": "User showing positive progression",
                        "recommendation": "Continue your current approach",
                        "confidence": 7,
                        "themes": ["progress", "stability"]
                    })
                }
            }]
        }
        
        history = [
            {"label": "sad", "timestamp": "2025-09-29T10:00:00Z"},
            {"label": "neutral", "timestamp": "2025-09-30T10:00:00Z"}
        ]
        
        analyzer = MoodAnalyzer()
        result = analyzer.analyze_mood("Feeling better today", user_history=history)
        
        self.assertEqual(result["label"], "improving")
        mock_openai.assert_called_once()
    
    def test_analyze_mood_empty_text(self):
        """Test that empty text raises ValueError."""
        analyzer = MoodAnalyzer()
        with self.assertRaises(ValueError):
            analyzer.analyze_mood("")
    
    def test_analyze_mood_text_too_long(self):
        """Test that text over 1000 chars raises ValueError."""
        analyzer = MoodAnalyzer()
        with self.assertRaises(ValueError):
            analyzer.analyze_mood("a" * 1001)
    
    @patch('shared.openai_client.openai.ChatCompletion.create')
    def test_analyze_mood_api_failure(self, mock_openai):
        """Test fallback when OpenAI API fails."""
        mock_openai.side_effect = Exception("API Error")
        
        analyzer = MoodAnalyzer()
        result = analyzer.analyze_mood("I feel confused")
        
        # Should return fallback response
        self.assertEqual(result["label"], "neutral")
        self.assertEqual(result["confidence"], 0)
    
    @patch('shared.openai_client.openai.ChatCompletion.create')
    def test_generate_playlist(self, mock_openai):
        """Test playlist generation."""
        mock_openai.return_value = {
            "choices": [{
                "message": {
                    "content": json.dumps([
                        {
                            "title": "Happy Song",
                            "artist": "Artist One",
                            "url": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3",
                            "reason": "Upbeat melody matches positive mood"
                        },
                        {
                            "title": "Energetic Beat",
                            "artist": "Artist Two",
                            "url": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-2.mp3",
                            "reason": "High energy track for motivation"
                        },
                        {
                            "title": "Joyful Tune",
                            "artist": "Artist Three",
                            "url": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-3.mp3",
                            "reason": "Cheerful rhythm complements happiness"
                        },
                        {
                            "title": "Positive Vibes",
                            "artist": "Artist Four",
                            "url": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-4.mp3",
                            "reason": "Feel-good anthem"
                        },
                        {
                            "title": "Uplifting Melody",
                            "artist": "Artist Five",
                            "url": "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-5.mp3",
                            "reason": "Inspirational and energizing"
                        }
                    ])
                }
            }]
        }
        
        analyzer = MoodAnalyzer()
        playlist = analyzer.generate_playlist("happy", "Feeling great", ["joy", "energy"])
        
        self.assertEqual(len(playlist), 5)
        self.assertIn("title", playlist[0])
        self.assertIn("artist", playlist[0])
        self.assertIn("url", playlist[0])
        self.assertIn("reason", playlist[0])


class TestMoodIngestEndpoint(unittest.TestCase):
    """Test the full mood ingest HTTP endpoint."""
    
    @patch('MoodIngest.MoodDatabase')
    @patch('MoodIngest.MoodAnalyzer')
    def test_mood_ingest_success(self, mock_analyzer_class, mock_db_class):
        """Test successful mood ingestion."""
        # Setup mocks
        mock_analyzer = MagicMock()
        mock_analyzer_class.return_value = mock_analyzer
        mock_analyzer.analyze_mood.return_value = {
            "label": "calm",
            "summary": "User feeling relaxed",
            "recommendation": "Enjoy the moment",
            "confidence": 7,
            "themes": ["peace", "relaxation"]
        }
        mock_analyzer.generate_playlist.return_value = [
            {
                "title": "Calm Piano",
                "artist": "Various",
                "url": "http://example.com/song.mp3",
                "reason": "Peaceful melody"
            }
        ]
        
        mock_db = MagicMock()
        mock_db_class.return_value = mock_db
        mock_db.create_mood_entry.return_value = {
            "id": "test-id-123",
            "timestamp": "2025-09-30T10:00:00Z"
        }
        
        # Create request
        req = func.HttpRequest(
            method='POST',
            body=json.dumps({
                "text": "Feeling calm today",
                "user_id": "test-user"
            }).encode('utf-8'),
            url='/api/MoodIngest',
            headers={'Content-Type': 'application/json'}
        )
        
        # Execute
        response = main(req)
        
        # Assert
        self.assertEqual(response.status_code, 200)
        response_data = json.loads(response.get_body())
        self.assertTrue(response_data["success"])
        self.assertEqual(response_data["mood_id"], "test-id-123")
        self.assertEqual(response_data["analysis"]["label"], "calm")
    
    def test_mood_ingest_missing_text(self):
        """Test error handling for missing text field."""
        req = func.HttpRequest(
            method='POST',
            body=json.dumps({"user_id": "test"}).encode('utf-8'),
            url='/api/MoodIngest'
        )
        
        response = main(req)
        self.assertEqual(response.status_code, 400)
        response_data = json.loads(response.get_body())
        self.assertIn("error", response_data)
    
    def test_mood_ingest_invalid_json(self):
        """Test error handling for invalid JSON."""
        req = func.HttpRequest(
            method='POST',
            body=b'invalid json',
            url='/api/MoodIngest'
        )
        
        response = main(req)
        self.assertEqual(response.status_code, 400)


if __name__ == '__main__':
    unittest.main()
```

#### Requirements File (`requirements.txt`)

```txt
# Azure Functions
azure-functions==1.18.0

# Azure SDKs
azure-cosmos==4.5.1
azure-identity==1.15.0

# OpenAI
openai==1.3.5

# LiveKit (for voice agent)
livekit==0.9.0
livekit-api==0.5.0

# HTTP & Networking
requests==2.31.0
aiohttp==3.9.1

# Testing
pytest==7.4.3
pytest-cov==4.1.0
pytest-asyncio==0.21.1

# Utilities
python-dotenv==1.0.0
```

#### Deliverables
- Working mood ingest API endpoint
- OpenAI integration functional with error handling
- CosmosDB CRUD operations implemented
- Unit tests passing with >80% coverage
- Local development environment ready

---

### Day 2 (Oct 2) — Frontend Skeleton & Text Flow

**Time:** 6-8 hours  
**Status:** Not Started

#### Flutter Project Initialization

```bash
# Create Flutter project
flutter create moodmapper
cd moodmapper

# Add dependencies
flutter pub add http provider just_audio livekit_client fl_chart shared_preferences
flutter pub add --dev flutter_test mockito build_runner
```

#### `pubspec.yaml`

```yaml
name: moodmapper
description: Voice-first mood tracking with AI analysis and music
version: 1.0.0+1

environment:
  sdk: '>=3.0.0 <4.0.0'

dependencies:
  flutter:
    sdk: flutter
  
  # State Management
  provider: ^6.1.1
  
  # Networking
  http: ^1.1.2
  
  # Audio
  just_audio: ^0.9.36
  
  # Voice
  livekit_client: ^1.5.5
  
  # Charts
  fl_chart: ^0.65.0
  
  # Local Storage
  shared_preferences: ^2.2.2
  
  # UI
  cupertino_icons: ^1.0.6
  intl: ^0.18.1

dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^3.0.1
  mockito: ^5.4.4
  build_runner: ^2.4.7

flutter:
  uses-material-design: true
  
  assets:
    - assets/images/
    - assets/icons/
```

### Complete Repository Quick Reference

```bash
# Essential development commands

# Backend
cd backend
source venv/bin/activate  # Windows: venv\Scripts\activate
func start                # Start local Functions
pytest tests/ -v          # Run tests
pytest tests/ --cov=. --cov-report=html  # Coverage report

# Frontend
cd mobile/moodmapper
flutter pub get           # Install dependencies
flutter run              # Run app
flutter test             # Run tests
flutter build apk        # Build Android APK
flutter build ios        # Build iOS (Mac only)

# Azure deployment
cd backend
func azure functionapp publish moodmapper-api

# Check logs
az functionapp log tail --name moodmapper-api --resource-group moodmapper-rg

# Database operations
az cosmosdb sql container show \
  --account-name moodmapper-cosmos \
  --database-name moodmapper \
  --name moods \
  --resource-group moodmapper-rg
```

---

## Testing & Quality

### Testing Strategy

**Backend Testing:**
- Unit tests for all functions (pytest)
- Integration tests for API endpoints
- Mock OpenAI and CosmosDB in tests
- Minimum 80% code coverage

**Frontend Testing:**
- Widget tests for all screens
- Unit tests for services and models
- Integration tests for API calls
- Minimum 70% code coverage

**End-to-End Testing:**
- Text flow: UI → API → OpenAI → UI
- Voice flow: LiveKit → transcription → API → UI
- Error scenarios and edge cases

### Sample Test Data

```json
{
  "test_moods": [
    {
      "text": "I feel anxious about tomorrow's presentation",
      "expected_label": "anxious",
      "expected_themes": ["stress", "anticipation"]
    },
    {
      "text": "Had an amazing day at the beach with friends!",
      "expected_label": "joyful",
      "expected_themes": ["happiness", "social"]
    },
    {
      "text": "Feeling pretty neutral, just a regular day",
      "expected_label": "neutral",
      "expected_themes": ["calm", "routine"]
    }
  ]
}
```

---

## CI/CD Workflows

### Workflow: Deploy Backend (`.github/workflows/deploy-backend.yml`)

```yaml
name: Deploy Backend to Azure

on:
  push:
    branches: [main, dev]
    paths:
      - 'backend/**'
      - '.github/workflows/deploy-backend.yml'
  pull_request:
    branches: [main]

env:
  PYTHON_VERSION: '3.10'
  AZURE_FUNCTIONAPP_NAME: 'moodmapper-api'

jobs:
  test:
    name: Run Tests
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v3
      
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: ${{ env.PYTHON_VERSION }}
      
      - name: Cache pip dependencies
        uses: actions/cache@v3
        with:
          path: ~/.cache/pip
          key: ${{ runner.os }}-pip-${{ hashFiles('**/requirements.txt') }}
          restore-keys: |
            ${{ runner.os }}-pip-
      
      - name: Install dependencies
        working-directory: ./backend
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
          pip install pytest pytest-cov pytest-asyncio
      
      - name: Run linting
        working-directory: ./backend
        run: |
          pip install flake8
          flake8 . --count --select=E9,F63,F7,F82 --show-source --statistics
          flake8 . --count --exit-zero --max-complexity=10 --max-line-length=100 --statistics
      
      - name: Run tests with coverage
        working-directory: ./backend
        run: |
          pytest tests/ --cov=. --cov-report=xml --cov-report=html -v
      
      - name: Upload coverage to Codecov
        uses: codecov/codecov-action@v3
        with:
          file: ./backend/coverage.xml
          flags: backend
          name: backend-coverage

  deploy:
    name: Deploy to Azure
    needs: test
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    runs-on: ubuntu-latest
    environment: production
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v3
      
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: ${{ env.PYTHON_VERSION }}
      
      - name: Install dependencies
        working-directory: ./backend
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
      
      - name: Login to Azure
        uses: azure/login@v1
        with:
          creds: ${{ secrets.AZURE_CREDENTIALS }}
      
      - name: Deploy to Azure Functions
        uses: Azure/functions-action@v1
        with:
          app-name: ${{ env.AZURE_FUNCTIONAPP_NAME }}
          package: './backend'
          publish-profile: ${{ secrets.AZURE_FUNCTIONAPP_PUBLISH_PROFILE }}
      
      - name: Notify deployment success
        if: success()
        run: echo "✅ Backend deployed successfully to production"
      
      - name: Notify deployment failure
        if: failure()
        run: echo "❌ Backend deployment failed"
```

### Workflow: Flutter CI (`.github/workflows/flutter-ci.yml`)

```yaml
name: Flutter CI

on:
  push:
    branches: [main, dev]
    paths:
      - 'mobile/**'
      - '.github/workflows/flutter-ci.yml'
  pull_request:
    branches: [main]

jobs:
  test:
    name: Test Flutter App
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v3
      
      - name: Set up Flutter
        uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.16.0'
          channel: 'stable'
      
      - name: Get dependencies
        working-directory: ./mobile/moodmapper
        run: flutter pub get
      
      - name: Analyze code
        working-directory: ./mobile/moodmapper
        run: flutter analyze
      
      - name: Run tests
        working-directory: ./mobile/moodmapper
        run: flutter test --coverage
      
      - name: Upload coverage
        uses: codecov/codecov-action@v3
        with:
          file: ./mobile/moodmapper/coverage/lcov.info
          flags: mobile
          name: mobile-coverage
  
  build:
    name: Build APK
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v3
      
      - name: Set up Flutter
        uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.16.0'
          channel: 'stable'
      
      - name: Get dependencies
        working-directory: ./mobile/moodmapper
        run: flutter pub get
      
      - name: Build APK
        working-directory: ./mobile/moodmapper
        run: flutter build apk --release
      
      - name: Upload APK artifact
        uses: actions/upload-artifact@v3
        with:
          name: app-release
          path: mobile/moodmapper/build/app/outputs/flutter-apk/app-release.apk
```

---

## Demo Script

### 3-Minute Live Demo Script

**[0:00-0:30] Opening Pitch**

> "Hi, I'm [Name] from Team MoodMapper. Mental wellness is crucial, but tracking our moods feels like homework. What if it was as natural as having a conversation?
>
> MoodMapper uses voice-first AI to turn mood logging into an effortless habit. Speak your feelings, get instant insights, and discover music that matches your emotional state. Let me show you."

**[0:30-2:00] Live Demo**

1. **Open app** (clean home screen)
   - "This is MoodMapper. Simple, clean, focused."

2. **Tap microphone button**
   - "Let me log a mood with my voice."
   - Speak: *"I'm feeling anxious about my presentation tomorrow. I've prepared but I'm still nervous."*

3. **Show live transcription**
   - "See the real-time transcription? Powered by LiveKit streaming."

4. **AI analysis appears** (3-4 seconds)
   - Label: "Anxious"
   - Summary: "Expressing concern about upcoming event despite preparation"
   - Recommendation: "Practice deep breathing; your preparation will serve you well"
   - Themes: stress, anticipation, readiness

5. **Scroll to playlist**
   - "AI instantly curated 5 songs to help manage this anxiety."
   - Tap play on first calming track
   - "That's a soothing piano piece to help calm pre-presentation nerves."

6. **Quick dashboard view**
   - Swipe to dashboard
   - "Here's my mood history with trends over time."

**[2:00-2:30] Technical Recap**

> "Under the hood: Flutter frontend for cross-platform mobile, Azure Functions serverless backend, LiveKit for real-time voice streaming, OpenAI GPT-4 for analysis and Whisper for transcription, CosmosDB for persistence.
>
> Everything's deployed, scalable, and production-ready. Full CI/CD pipeline with automated testing."

**[2:30-3:00] Impact & Vision**

> "MoodMapper transforms mood tracking from a chore into a conversation. It's immediate, natural, and actually helpful.
>
> Next steps: Spotify integration for real playlists, long-term pattern analysis, and personalized recommendations based on your emotional journey.
>
> This is mental wellness made effortless. Thank you!"

---

## Post-Hackathon Roadmap

### FNB App of the Year Competition (Due: Oct 24)

**Week 1 (Oct 11-17): Core Enhancements**
- Spotify API integration for licensed music
- YouTube Music API as alternative
- Enhanced UI/UX with animations
- User authentication (OAuth 2.0)
- Biometric login (Face ID/Touch ID)

**Week 2 (Oct 18-24): Production Polish**
- Advanced analytics dashboard
- Push notifications for check-ins
- Offline mode with sync
- Performance optimization
- Security audit
- Privacy policy & GDPR compliance

**Week 3 (Final Push)**
- App Store submission prep
- Marketing materials
- Final demo video (professional)
- Press kit
- Submission

---

## Delivery Checklist

### Pre-Hackathon (Day 0)
- [ ] Repository created with proper structure
- [ ] Azure resources provisioned
- [ ] API keys obtained (OpenAI, LiveKit)
- [ ] Figma prototypes completed
- [ ] Team roles clearly assigned

### Core Development (Days 1-7)
- [ ] Backend API fully functional
- [ ] Frontend UI implemented
- [ ] Voice flow working end-to-end
- [ ] Music player operational
- [ ] Dashboard displaying data

### Final Sprint (Days 8-10)
- [ ] CI/CD pipelines active and tested
- [ ] End-to-end testing complete
- [ ] Demo rehearsed multiple times
- [ ] Backup video recorded
- [ ] Submission package ready
- [ ] Pitch deck finalized

### Submission Package
- [ ] GitHub repo public/accessible THONIFHO Muhali 
- [ ] Deployed backend URL documented
- [ ] APK or TestFlight link provided
- [ ] Demo video uploaded
- [ ] README with setup instructions
- [ ] Architecture diagram included
- [ ] One-pager mapping to judging criteria

---

> Thank you,