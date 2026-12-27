# Production-Ready Automations

Two n8n automation projects from an AI automation course. Each folder has its workflow export and a README that states what was tested and what was not.

| Project | Folder | Status | What that means |
|---|---|---|---|
| Module 9: Course Inquiry Auto-Triage Bot (n8n + Claude) | [module-9-course-inquiry-triage](module-9-course-inquiry-triage/) | Built step by step and tested, with failure logs kept | Runs locally; a hosted run is not yet done. Open issues are listed in the Fixing note. |
| Module 10: Bengali YouTube Automation Agent (n8n, Kling, ElevenLabs, YouTube) | [module-10-youtube-automation](module-10-youtube-automation/) | Tested once and revised in parts | Full run of Part 1 → Part 2 completed once, through the decline path. Approve path tested on a test copy by running Part 2 alone, after a timing fix. |

Status key: **Live** = running on a public URL. **Built step by step and tested, with failure logs kept** = built in stages and tested, failures kept as evidence, runs locally, not hosted yet. **Tested once and revised in parts** = a full run was completed once; later changes were tested part by part.

No credentials are committed. Workflow exports have webhook IDs, instance IDs, and credential IDs replaced with placeholders. Re-select credentials after import.
