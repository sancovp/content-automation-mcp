# Content Automation MCP

> Automated Video Production for AI Agent Demonstrations

[![Part of STARSYSTEM](https://img.shields.io/badge/Part%20of-STARSYSTEM-blue)](https://github.com/sancovp/starsystem-metarepo)
[![Status: Coming Soon](https://img.shields.io/badge/Status-Coming%20Soon-yellow)](https://github.com/sancovp/content-automation-mcp)

**Content Automation MCP** provides tools for automated demo video production using OBS, container orchestration, and video editing pipelines.

## The Vision

This MCP enables fully automated demo video creation:
1. Spin up fresh sandbox container
2. Install target MCP from PyPI
3. Start OBS recording
4. Run demonstration agent (via FlightSim)
5. Stop OBS on success
6. Clean and anonymize container
7. Export container image + recording
8. Inject into video timeline
9. Add templated intro/outro/CTA
10. Output final video

## The Pattern

**Problem:** Creating demo videos is time-consuming and manual

**Pattern:** 
```
Testing = Content Creation

Quality Assurance → Recording → Video
        ↓              ↓          ↓
    Automated      Captured   Published
```

**Why this works:**
- Verification proves it works
- Recording captures real usage
- Automation scales to all repos
- Every test = one video

## Installation

It can't be installed: this repository holds its description and no program yet.

### Claude Code Setup

```json
{
  "mcpServers": {
    "content-automation": {
      "command": "content-automation-server",
      "env": {
        "OBS_PATH": "/path/to/obs",
        "DOCKER_SOCKET": "/var/run/docker.sock"
      }
    }
  }
}
```

## Core Tools

### OBS Control
- `start_obs_recording(session_name)` - Start recording
- `stop_obs_recording()` - Stop and save
- `obs_status()` - Check if recording

### Container Management
- `create_sandbox(base_image)` - Fresh container
- `install_mcp_in_sandbox(mcp_name)` - Install from PyPI
- `cleanup_sandbox()` - Anonymize and prepare for export
- `export_sandbox_image()` - Save cleaned container

### FlightSim Integration
- `run_demo_agent(flight_config)` - Execute demonstration
- `record_agent_session(agent_config)` - Run + Record
- `verify_demo_success()` - Check if demo worked

### Video Pipeline
- `inject_recording_to_timeline(video_path)` - Add to timeline
- `add_templated_intro()` - Prepend intro
- `add_templated_outro()` - Append CTA
- `generate_bridge_content(context)` - AI-generated transitions
- `generate_voiceover(script)` - AI voiceover
- `render_final_video()` - Export finished video

## The Automation Flow

```python
# This becomes one command:
content_automation.generate_demo_video(
    mcp_name="starlog-mcp",
    demo_type="quickstart",
    output_path="videos/starlog_demo.mp4"
)

# Internally does:
# 1. Spin up container
# 2. Install starlog-mcp
# 3. Start OBS
# 4. Run FlightSim demo agent
# 5. Stop OBS on success
# 6. Clean container
# 7. Build video timeline
# 8. Render final video
```

## Use Cases

### Repository Demo Videos
Generate demonstration video for any STARSYSTEM MCP automatically.

### Tutorial Series
Create consistent tutorial videos with templated structure.

### Test Documentation
Convert test runs into visual documentation.

### Version Comparisons
Show differences between versions visually.

## Architecture

```
content-automation-mcp/
├── obs_controller.py (OBS control)
├── sandbox_manager.py (Docker containers)
├── flightsim_runner.py (Agent orchestration)
├── video_pipeline.py (Timeline + rendering)
└── templates/
    ├── intro.mp4
    ├── outro.mp4
    └── transitions/
```

## Integration

### With FlightSim
Uses FlightSim to orchestrate demonstration agents.

### With STARLOG
Tracks video production sessions and results.

### With OBS
Direct control over recording start/stop.

### With Docker
Manages sandbox environments for clean demonstrations.

## Status: In Design

This repository is a placeholder capturing the vision for automated content production. Implementation coming after README sprint is complete.

**The Roadmap:**
1. Polish all STARSYSTEM READMEs
2. Build content automation MCP
3. Generate demo videos automatically
4. Launch YouTube channel with proof of concept
5. Scale to all 16 repos

## The Philosophy

Manual video creation doesn't scale. Automated video creation from quality assurance does.

The system that tests itself can also document itself.

**Testing is content. Content is testing.**

---

*Part of [STARSYSTEM](https://github.com/sancovp/starsystem-metarepo) - Isaac's compound intelligence ecosystem*
