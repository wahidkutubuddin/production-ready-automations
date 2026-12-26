# Production-Ready Automations

Two n8n automation projects from an AI automation course. Each folder has its workflow export and a README that states what was tested and what was not.

| Project | Folder | Status | What that means |
|---|---|---|---|
| Module 9: Course Inquiry Auto-Triage Bot (n8n + Claude) | [module-9-course-inquiry-triage](module-9-course-inquiry-triage/) | Demo | Built to production standard. Runs locally; a hosted run is not yet done. |
| Module 10: Bengali YouTube Automation Agent (n8n, Kling, ElevenLabs, YouTube) | [module-10-youtube-automation](module-10-youtube-automation/) | Tested in parts | Decline path tested end to end. Approve path tested on a test copy; the final workflow's approve path is pending. |

Status key: **Live** = running on a public URL. **Demo** = runs locally, not hosted. **Tested in parts** = some steps tested, not end to end.

No credentials are committed. Workflow exports have webhook IDs, instance IDs, and credential IDs replaced with placeholders. Re-select credentials after import.
