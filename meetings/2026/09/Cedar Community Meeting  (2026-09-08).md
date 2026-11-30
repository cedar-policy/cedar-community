# Cedar Community Meeting  (2026-09-08) #

  * Introductions of new people
  * Governance updates
  * SC membership
  * Submitted topics (if any)
  * Marketing coordination
      * Https://cedarling.dev new website from Gluu. Barrier too high for JS community, JS specific outreach. Policy authoring still challenging
      * OpenID AuthZen policy store endpoint proposal from Gluu. 
          * Would appreciate input from Cedar folks
          * https://htmlpreview.github.io/?https://github.com/nynymike/AuthZen_Policy_Store/blob/main/draft-schwartz-authzen-policy-store.html 
      * Lucas and Phil spoke to Mary at The Stack https://www.thestack.technology/cedar-the-access-control-building-block-thats-perfectly-timed-for-ai-agents/
      * Lucas to speak at MCP Dev Summit+KubeCon: https://events.linuxfoundation.org/mcp-dev-summit-toronto/program/schedule/?id=1263742
  * Any other SC business

  * Reviewed Cedar Project Groupings and maintainer teams - https://hackmd.io/@cedar-policy/rklDL1COzg
  * Action items:
    * Julian to reach out to Kevin Hakanson to join community meetings - DONE
    - Julian to reach out to Emina - DONE
    - Julian to add Victor Moreno who owns wasm bindings as maintainer for Cedar bindings - TBD
    - Create github teams to align with cedar project groupings
    - John K - confirm with Mike Hicks and Charlie Murphy - ongoing contribution level
    - John K - Follow up with Cedar Python
  * Core Maintainer group membership
  * Open RFCs:
      * Schema fragments: https://github.com/cedar-policy/rfcs/pull/116: 
          * Useful to also add external actions not just entities
      * Path/extended like: https://github.com/cedar-policy/rfcs/pull/115
  * Open PRs:
      * TPE PRs:
          * https://github.com/cedar-policy/cedar/pull/2547 
          * https://github.com/cedar-policy/cedar-spec/pull/1015
      * After they are merged TPE will be stabilizied. Comments requested for API.
          * Weird that `tpe` function is on policy set. Move closer to `is_authorized`
      * Update Partial Evaluation RFC to include new `tpe` API.
      * After this is merged, we will remove old Partial Evaluation. PE does not require well-typed policies, TPE will. Should make an announcement/call-out. 
  * Open Issues
  * Any Other Cedar Core Maintainer Business
    * Whether to try out GH-provided security audits.
    * Register for KubeCon / Maintainer Summit