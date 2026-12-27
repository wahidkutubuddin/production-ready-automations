# Module 10: Bengali YouTube Automation (n8n)

Two n8n workflows that produce a Bengali explainer video and publish it to YouTube, with a human approval step before anything goes public.

## What it does

1. **Part 1 (`M10_P1_Production.json`):** takes a topic, writes a 65-word Bengali script in 3 sections, generates 5 images, turns each into a 6-second Kling clip, creates Bengali narration with ElevenLabs, then sends the job to Part 2.
2. **Part 2 (`M10_P2_Merged.json`):** backs up the clips to Google Drive, joins them with Upload-Post FFmpeg, adjusts the length to 27–30 seconds so narration and video match, saves the adjusted MP4 to Drive, uploads it to YouTube as **Private**, and emails a reviewer. Only an explicit Approve makes it **Public**. Disapprove or no reply leaves it Private.

`M10_P2_Merged.json` is the production Part 2 workflow. `M10_P2_UploadPost_Workflow.json` is the earlier Part 2 version, kept for the timing-fix tests.

## What was tested

- **Full run, Part 1 → Part 2:** completed once, through the decline path. The video was saved as Private and then declined.
- **Approve path:** not tested end-to-end. The approve-to-Public step is configured but has not been run to completion. (Part 2 was re-run after a timing fix; that run covered the decline path.)
- **Timing fix:** narration and video timing were corrected so the voice and clips match. A word that was dropped in the first version fits correctly after the fix.

## What was not tested

- Approve-to-Public path (see above).
- Kling cost in real use. The official rate is 0.6 units per second at 720p, so one full run needs about 18 units.

## Known limits

- Kling is a paid API with no free tier. A $10 pack covers roughly 3 full runs.
- The ElevenLabs free plan is for non-commercial use only.
- The Upload-Post free plan includes 30 minutes of media per month.
- The approval link opens only in the mailbox that received the email.
- Part 1 has no retry if Kling or ElevenLabs fails mid-run.

## Setup

Workflows are sanitized. Webhook IDs, the n8n instance ID, credential IDs, and Drive folder IDs are replaced with placeholders. Before running:

1. Re-create each credential in n8n. Check each HTTP and API node in the workflow to see which credential it uses: Kling, ElevenLabs, Upload-Post, OpenAI, and Google Drive.
2. Replace the `<DRIVE_FOLDER_ID>` placeholder with your own Drive folder.
3. Replace the `<REDACTED>` webhook placeholders with the webhook URLs n8n generates when you activate each workflow.
4. Set your reviewer email in the approval step.

No API keys are stored in these files.
