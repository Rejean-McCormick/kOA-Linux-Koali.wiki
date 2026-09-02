<!-- Explanatory wiki projection. Normative authority remains in the repository and subsystem documentation. -->

# UCKK

> **Reading model:** The main path explains what the kOA ecosystem enables. The technical reference explains how kOA-Linux hosts, isolates, verifies, and operates those capabilities. Product-specific details remain in each subsystem's own documentation.

UCKK is an external Moodle platform for online learning, courses, pathways, activities, resources, and learning communities.

It is not an internal kOA-Linux subsystem and does not define the kOA ecosystem. Its own Mediatheque is distinct from the local kOA Mediatheque.

Where enabled, kOA-Linux can support two explicit operations:

- `publish_to_uckk` — publish an authorized local representation as a distinct UCKK object;
- `import_from_uckk` — import a selected UCKK resource as a distinct local offline copy.

There is no implicit database merge or generic `sync_mediatheques` operation.
