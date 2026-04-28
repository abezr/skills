---
name: meta-review-screencast
description: Use when recording or assembling Meta/Facebook/Instagram App Review screencasts, especially instagram_manage_messages videos that must show Instagram Direct, Justo Manager, AI replies, handoff, or a single uploadable review video. Prevents wrong-window capture, IDE/Codex focus leaks, stale Chrome frames, and videos with no visible new message/reply.
---

# Meta Review Screencast

Use this skill for Meta App Review recording work, especially when the reviewer needs one video for `instagram_manage_messages` or related Instagram messaging permissions.

## Goal

Produce a reviewer-ready video that visibly proves the requested permission:

1. A guest sends a new Instagram Direct message.
2. The app/backend processes it.
3. The AI or manager response appears back inside Instagram Direct.
4. If needed, the video also shows Justo Manager inbox/handoff/legal pages.

## Golden Rule

Do not trust a recording until extracted frames prove the right pixels. A valid Instagram-side clip must show:

- The real Instagram Direct tab/window, not Codex, VS Code, Teams, WhatsApp, or another browser profile.
- A new guest message typed/sent during the clip.
- A new response received in the same Instagram thread during the clip.
- No long frozen section after the useful action is done.

## Workflow

1. Locate the real Instagram window.

Key point: enumerate native Windows top-level windows and find the actual title, usually `Instagram - Messages - Google Chrome` or `Instagram Messages - Google Chrome`.

Why: Chrome profile/window mixups are common. A stale HWND or wrong Chrome profile can record login pages, IDE, or unrelated tabs.

2. Restore the target window before typing or recording.

Key point: if the target rect is offscreen/minimized, for example `-18286,-18286,...`, call `ShowWindow`, `MoveWindow`, `BringWindowToTop`, and `SetForegroundWindow`.

Why: Windows may keep the shared Instagram tab alive but offscreen, while foreground input goes to Codex or another app.

3. Verify foreground with a screenshot before sending input.

Key point: take a real `ImageGrab`/visible screenshot and inspect it.

Why: `GetForegroundWindow()` can look correct while user focus or screen-share focus is not what the final recording sees.

4. Send the guest message only after the screenshot shows Instagram and the input box is focused.

Key point: prefer Win32 `SendInput` Unicode typing over clipboard paste when focus is fragile.

Why: clipboard paste / Enter can silently land in the wrong app, search field, or browser chrome.

5. Record the Instagram proof clip.

Key point: capture the visible target window only after it is on-screen and foreground.

Why: `PrintWindow` can be useful for stable pixels but may record stale Chrome surfaces; visible capture reflects what Meta reviewers see.

6. Extract frames and inspect them.

Key point: sample early, action, response, and final frames, for example `2s`, `12s`, `25s`, `45s`, `70s`, and near the end.

Why: a video can "exist" while containing one good frame followed by IDE, or while never showing a new message.

7. Assemble the one-file review package only after frame validation.

Key point: concatenate the main reviewer flow with the Instagram-side proof clip if Meta accepts only one upload.

Why: Meta's upload field often allows one file, so the final file should include both app-side flow and Instagram-side proof.

## Guardrails

- Do not keep working with a recording if sampled frames show Codex, VS Code, Teams, WhatsApp, a wrong Chrome profile, or a static Instagram frame with no new message.
- Do not upload the "final" combined video until it has been frame-checked.
- Do not rely on the browser tab title alone when multiple Chrome profiles are open.
- Do not continue typing after the first sign that text is landing outside Instagram.
- Do not use old failed artifacts as final evidence; create a new timestamped folder and keep bad files clearly separate.

## Practical Commands

Use escalated PowerShell/Python for window focus and screenshots because GUI operations need the real desktop session.

Enumerate candidate windows:

```powershell
@'
import ctypes, sys
from ctypes import wintypes
sys.stdout.reconfigure(encoding="utf-8", errors="replace")
user32 = ctypes.WinDLL("user32", use_last_error=True)
WNDENUMPROC = ctypes.WINFUNCTYPE(ctypes.c_bool, wintypes.HWND, wintypes.LPARAM)
user32.EnumWindows.argtypes = [WNDENUMPROC, wintypes.LPARAM]
user32.GetWindowTextLengthW.argtypes = [wintypes.HWND]
user32.GetWindowTextW.argtypes = [wintypes.HWND, wintypes.LPWSTR, ctypes.c_int]
class RECT(ctypes.Structure):
    _fields_ = [("left", ctypes.c_long), ("top", ctypes.c_long), ("right", ctypes.c_long), ("bottom", ctypes.c_long)]
@WNDENUMPROC
def cb(hwnd, lparam):
    n = user32.GetWindowTextLengthW(hwnd)
    if n <= 0:
        return True
    buf = ctypes.create_unicode_buffer(n + 1)
    user32.GetWindowTextW(hwnd, buf, n + 1)
    title = buf.value
    if any(s.lower() in title.lower() for s in ["instagram", "chrome", "meta", "app review"]):
        r = RECT()
        user32.GetWindowRect(hwnd, ctypes.byref(r))
        print(f"{int(hwnd)}\t{r.left},{r.top},{r.right},{r.bottom}\t{title}")
    return True
user32.EnumWindows(cb, 0)
'@ | python -
```

Extract verification frames:

```powershell
$ff='C:\Users\hp\AppData\Local\Microsoft\WinGet\Packages\Gyan.FFmpeg_Microsoft.Winget.Source_8wekyb3d8bbwe\ffmpeg-8.1-full_build\bin\ffmpeg.exe'
$video='<path-to-recorded-video.mp4>'
$frames='<artifact-dir>\frames'
New-Item -ItemType Directory -Force -Path $frames | Out-Null
foreach ($s in 2,12,25,45,70,88) {
  & $ff -y -ss $s -i $video -frames:v 1 (Join-Path $frames "frame-$s.png") 2>$null | Out-Null
}
```

Combine one-file review package:

```powershell
$ff='C:\Users\hp\AppData\Local\Microsoft\WinGet\Packages\Gyan.FFmpeg_Microsoft.Winget.Source_8wekyb3d8bbwe\ffmpeg-8.1-full_build\bin\ffmpeg.exe'
$main='<main-reviewer-flow.webm>'
$ig='<validated-instagram-proof.mp4>'
$out='<final-meta-review-package.mp4>'
& $ff -y -i $main -i $ig -filter_complex "[0:v]fps=25,scale=1440:900:force_original_aspect_ratio=decrease,pad=1440:900:(ow-iw)/2:(oh-ih)/2,setsar=1[v0];[1:v]fps=25,scale=1440:900:force_original_aspect_ratio=decrease,pad=1440:900:(ow-iw)/2:(oh-ih)/2,setsar=1[v1];[v0][v1]concat=n=2:v=1:a=0[out]" -map "[out]" -c:v libx264 -preset medium -crf 23 -pix_fmt yuv420p $out
```

## Self-Check Before Final Answer

- The final answer points to the final uploadable video path.
- The final answer also points to the Instagram-only proof clip when useful.
- At least one inspected frame shows the new Instagram guest message.
- At least one inspected frame shows the Instagram-side response.
- The final video is not the known-bad "IDE in frame" or "only one correct Instagram frame" artifact.
