**Intended Progress**

The primary objective for Sprint 1 was to establish a functional local environment and begin the architectural assessment for Track A (AI Quality Control). Given the complexity of Wayloom’s dementia screening logic, we planned to focus on bridging the frontend to the backend while evaluating model performance.

● Broad Overview: Initializing the system framework, containerizing the environment, and beginning a feasibility study on architecture improvements and new LLM models (specifically testing the integration of Gemini as a primary model and Groq for low-latency inference).

● Joe Kaceli: Planned to define the “Gold Standard” metrics for AI response accuracy and begin the feasibility study for the AI Quality Control dashboard.

● Mohamed Alaoua: Planned to verify the FastAPI backend endpoints and ensure the MongoDB schema was optimized for storing screening logs.

● Taher Turki: Planned to containerize the entire stack and establish the authentication bridge between the Next.js frontend and the FastAPI backend.

**Progress Reflection**

Despite receiving a fundamentally broken and incomplete codebase, the team has successfully stabilized the infrastructure. We transformed a repository that would not compile into a fully containerized ecosystem.

● Broad Overview: We have successfully integrated the system, implemented architecture improvements to handle cross-origin authentication, and verified that the backend can now communicate with both Gemini and Groq.

● Joe Kaceli: Joe successfully mapped out the logic for the AI Quality Control architecture, ensuring that the infrastructure fixes support the upcoming prompt-auditing modules.

● Mohamed Alaoua: Mohamed validated the backend seeding process, confirming that the ROOT user and default plans were correctly injected into the database.

● Taher Turki: Taher implemented critical hotfixes, including recreating the missing lib directory architecture (api.ts, utils.ts, auth-context.tsx) and resolving the CRLF/LF line-ending conflicts preventing the backend from booting.

**Problems Encountered**

Our current progress was at a standstill for the vast majority of this sprint. This was not a failure of team effort, but a direct result of critical delays and missing assets from the sponsor side.

● Broad Overview: During the first week of the sprint, the sponsor was out of the country at a conference, making communication impossible. During the second week, code access was finally granted on Thursday—only 3 days before the deadline. Upon inspection, the provided code was “broken,” missing critical library folders (lib), Nginx configurations, and environment templates.

● Joe Kaceli: Joe noted that the lack of documentation regarding intended API paths resulted in “API Drift,” where the frontend was calling endpoints that did not exist in the backend.

● Mohamed Alaoua: Mohamed encountered significant health-check failures in Docker because the repository was missing a mongo-init.js file, which Docker incorrectly attempted to mount as a directory.

● Taher Turki: Taher had to manually recreate the entire library architecture and convert all entrypoint scripts from Windows (CRLF) to Linux (LF) format to allow the containers to start.

**Projected Progress**

Now that we have successfully “resuscitated” the platform, we are moving immediately into the core Track A requirements.

● Broad Overview: Sprint 2 will focus on testing new models (Gemini 3 Pro) for screening accuracy and building the Quality Control audit trail.

● Joe Kaceli: Will lead the effort in designing the Quality Control test suites to monitor for hallucinations in the AI’s results.

● Mohamed Alaoua: Will implement the “institution-request” endpoints and logging system.

● Taher Turki: Will focus on squashing the remaining 404 routing errors and finalizing the transition of the codebase to the university GitHub repository.

**Teamwork Reflections**

The communication and work effort of the team has been wonderful considering what we have had to work with in the beginning of Sprint 1. The sponsor was overseas at a conference where the time difference was drastic; therefore, it slowed down our communication for a period of time. Joe believes that the project is going fairly well overall considering the severe handicap of receiving the code only 72 hours before the deadline. He feels that now that we have fully “resuscitated” the infrastructure and verified Gemini/Groq connections, the team is well-positioned to ensure quality completion of Track A. He believes Taher and Mohamed have been great to work with as their communication and effort has been above and beyond what is expected. Mohamed believes that the team’s technical resilience has been the highlight of this sprint. Despite inherited technical debt and missing files, the team remained on the same page. Mohamed noted that the team had to spend significant time fixing a broken repository rather than building new features, but believes this has built a strong foundation of trust that will allow for faster development in Sprint 2. Taher reflects that while the first week was lost to the sponsor’s unavailability, the team’s ability to pivot into “emergency recovery mode” was a major win. He believes that the Gitflow is working well, especially after the transition to the new university repository. However, Taher believes that by finding ways to break technical infrastructure tickets into even smaller ones, the burndown chart will show a much more accurate representation of the team’s work on future sprints.

**Conclusion**

The project is currently healthy and “online” for the first time. While the first 80% of the sprint was lost due to sponsor absence and late code delivery, the team successfully stabilized the Wayloom platform in the final 72 hours. We are now in a position where the backend, frontend, and database are communicating perfectly.

**Major Commits & Deliverables**
● Infrastructure Fixes (2ad3c75): Force-added missing lib folder, fixed Nginx configurations, and converted scripts to LF.
● Auth Bridge (f6c7a2b): Implemented the auth-context.tsx and api.ts to bridge the frontend to the backend.
● Docker Stabilization: Resolved MongoDB and Backend health-check crashes.

