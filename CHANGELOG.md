# Changelog

## 1.13.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.12.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.11.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.10.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.9.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.8.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.7.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.6.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.5.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.4.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.3.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.2.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.1.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.0.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-10-24

### Added
- Initial FastAPI backend with health endpoints
- Job management API (create, list, get, status, download, cancel)
- SQLite/PostgreSQL database with SQLAlchemy models
- OIDC authentication with Keycloak integration
- React + TypeScript + Vite frontend
- Job dashboard with filtering and pagination
- Job creation form with validation
- Job detail page with live status polling
- Docker Compose with backend, frontend, PostgreSQL, Keycloak
- Comprehensive test suite (backend + frontend)
- CI/CD pipeline configuration

### Security
- OIDC authorization code flow with PKCE
- Role-based access control (viewer/operator/admin)
- HttpOnly cookies with CSRF protection
- No hardcoded secrets or demo mode in production

## [Unreleased]

### Fixed
- Added webhook_url column to Job model (backend/app/models/job.py)
- Updated create_job endpoint to pass webhook_url from JobCreate schema
- Updated create_agent_job endpoint to pass webhook_url from AgentJobCreate schema
- Fixed `asyncio.get_event_loop()` deprecation in `backend/app/services/video_renderer.py:_encode_video`, replaced with `asyncio.get_running_loop()`
- Extended `test_create_agent_job_validation` to cover all `AgentJobCreate` fields and validation constraints (width ge=100, le=7680, fps ge=1, le=120, duration ge=0.1, le=3600, pattern mp4/webm)

### Planned
- Headless browser video rendering engine
- Scene composition with timeline editor
- Webhook callbacks for job completion
- Template library for common video formats
- GPU-accelerated rendering support
