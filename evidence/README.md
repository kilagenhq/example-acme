# evidence/

A staging area. Nothing in here is committed except this file.

A collector puts an artefact somewhere the organisation already keeps such
things — a document store, an evidence platform, a ticket — and writes back one
fact: the day it was produced. That date goes into
`program/model/evidence-state.yml`; where the evidence is kept is declared once
in `program/model/evidence.yml`. The artefact itself does not go anywhere in
the repository.

That is deliberate, and it is the reason `.gitignore` excludes everything here.
A committed blob stays reachable by its hash long after it is deleted, the clone
grows without bound, and evidence is the category most likely to hold personal
data — a screenshot of an access review is a list of names. The repository holds
the record that something was proven and where the proof is. It does not hold
the proof.

If you are running a collector locally, this is where its working files land
before they are uploaded. Clear it out afterwards; nothing here is a source of
truth.
