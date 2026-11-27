# Models Trainer

A browser-based practice tool for the semantics of first-order logic, with three levels of difficulty and an option to include identity.

**Arguments.** Students decide whether a first-order argument is valid, then justify their answer.

- **If it is invalid**, they build a countermodel. They set the domain size and choose each name's referent. They tick the extension of each predicate, using a grid for two-place relations. The app checks that the premises come out true and the conclusion false.
- **If it is valid**, they put together a proof about models from shuffled steps: suppose there is a model where the premises are true and the conclusion false, and derive a contradiction. The steps spell out how assignments of objects to variables work, for example: "Since (∃x)(Fx ∧ Gx) is true in M, there is an object, call it d₁, such that (Fx ∧ Gx) is true in M when x is assigned d₁." At Medium and Hard, some of the steps on offer are invalid and must be left out.

**Truth in a model.** Students are given a model and a formula and work out its truth value assignment by assignment. Each quantifier gets one row for each object in the domain, down to atomic look-ups such as "Is ⟨1, 2⟩ in Rᴹ?". The app marks every value. The same exercise is available for checking a countermodel.

Every question has a model answer: a written proof, or a countermodel with its truth values worked out in full.

## Using it

Open the site's link in any web browser. Nothing needs to be installed, and no sign-in is required. Scores are kept only in the student's own browser, and no data is collected or sent anywhere.

## Files

- `index.html`: the whole app, in a single self-contained file.

## Updating

Upload a new `index.html` to replace the old one. The site's address stays the same.
