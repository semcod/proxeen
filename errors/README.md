# Error Catalog — semcod/proxeen

Consumer error catalog required by `wellmanifest/logs`, derived from `backend/capture.py`, `backend/shell_agent.py`, `backend/vlm_ocr_engine.py`, and `backend/settings.py`.

## Runtime Exceptions

| Message / Exception | Source | Summary |
| --- | --- | --- |
| `Wayland frame not available` | `backend/capture.py` | Raised (`RuntimeError`) when screencast daemon does not provide a Wayland frame. |
| `Action not found` | `backend/shell_agent.py` | Raised (`ValueError`) when an unknown `action_id` is requested. |
| `litellm not installed` | `backend/vlm_ocr_engine.py` | Raised (`RuntimeError`) when optional `litellm` dependency is absent. |
| `VLMOCREngine uses extract_from_b64, not _extract` | `backend/vlm_ocr_engine.py` | Raised (`NotImplementedError`) if `_extract` is invoked directly. |
| `optimization_priority` / `hardware_profile` / `prefer_local_ocr` / `prefer_local_llm` / `analysis_mode` / `ocr_engine` / `tts_engine` validation | `backend/settings.py` | Raised (`ValueError`) when a setting value is outside its allowed set. |
