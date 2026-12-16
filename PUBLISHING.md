# Publishing guide — review before uploading

1. Read each case study. Remove any detail you are not permitted to disclose under employment, client or confidentiality obligations. Review the CV's claims for accuracy; no employment dates or certification status are included in the public README because they may have changed.
2. Create a GitHub repository named `enterprise-architecture-portfolio`. Start private until review is complete. Upload the contents of this folder to that repository root (not the parent ZIP directory). The root README links to the case studies. Mermaid diagrams render in GitHub Markdown.
3. Optionally create a separate public repository with the exact same name as your GitHub username. Copy the contents of `profile/README.md` into that repository's root README, replace `YOUR_GITHUB_USERNAME` with your real username, and verify the link. Do not publish the placeholder.
4. Add repository description: `Enterprise solution architecture case studies | Azure, .NET, distributed systems and AI-assisted modernization`.
5. Suggested repository topics: `solution-architecture`, `azure`, `dotnet`, `microservices`, `system-design`, `event-driven-architecture`, `legacy-modernization`, `spec-driven-development`.
6. After verifying links, diagrams, confidentiality and permissions, make the portfolio public if appropriate and pin it on your GitHub profile. Add the verified portfolio URL to your CV and LinkedIn Featured section.
7. Implement one or two clean-room demos in independent repositories using synthetic fixtures; link them only after build/test verification. Start with AI-assisted modernization or FX streaming, then the kiosk vertical slice.

## Before making public

- [ ] Review all descriptions against actual work and authorization to disclose.
- [ ] Remove internal endpoints, client identifiers, personal records, credentials and employer code.
- [ ] Do not present illustrative NFRs as measured results or proposed technologies as actual production choices.
- [ ] Replace the profile username placeholder and verify all links.
- [ ] Review diagram rendering and mobile readability.
- [ ] Choose a license only for material you own and have permission to license. No license is assumed by this package.

The package contains Markdown architecture documentation only; no GitHub repository has been created or uploaded, and no application code or live deployment is included.
