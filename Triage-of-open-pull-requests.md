Open PRs vaguely in order of leverage where we can most quickly get to  mergeable with the least effort.

## 🧸 Approved PRs

Some PRs [in review approved state](https://github.com/mastodon/mastodon/pulls?q=is%3Aopen+is%3Apr+author%3Amjankowski+review%3Aapproved) -- might be mergeable, or might need feedback.

## 😻 Coverage cleanup

Mix of cleanup/change/add/rename to existing specs, but no changes to any app code.

- Controller spec conversions to either request/system specs, along the lines of previous PRs -- [settings/profiles](https://github.com/mastodon/mastodon/pull/32319), [settings/verifications](https://github.com/mastodon/mastodon/pull/32322), [settings/preferences/*](https://github.com/mastodon/mastodon/pull/32396), [statuses_cleanup](https://github.com/mastodon/mastodon/pull/32398), [statuses/activity](https://github.com/mastodon/mastodon/pull/32449)
- Factory reductions, similar to previous -- [move worker](https://github.com/mastodon/mastodon/pull/32311), [misc worker specs](https://github.com/mastodon/mastodon/pull/32317)
- Misc other...
  - body_json_types - https://github.com/mastodon/mastodon/pull/32064/files
  - Move regex specs - https://github.com/mastodon/mastodon/pull/32431/files
  - Clean up scheduled status spec - https://github.com/mastodon/mastodon/pull/32477/files
  - Add/improve report - https://github.com/mastodon/mastodon/pull/32478/files
  - Custom filter expand/improve - https://github.com/mastodon/mastodon/pull/32479/files

## ⚽️ Housekeeping

Non-code tidy up or organization stuff...

- Aggregate failures globally - https://github.com/mastodon/mastodon/pull/32059/files
- Improve binstubs - https://github.com/mastodon/mastodon/pull/32335

## 🐷 More coverage with small refactor

Mostly spec updates/additions ... but some lightweight app refactor as well...

- Tag display name - https://github.com/mastodon/mastodon/pull/31884/files
- AccountPin - https://github.com/mastodon/mastodon/pull/31935/files
- Controller to system convert, lightweight association refactor - https://github.com/mastodon/mastodon/pull/32318/files
- Add coverage and use `tag.span` - https://github.com/mastodon/mastodon/pull/32405/files
- Organize validation spec, model uniqueness change (maybe bug fix?) - https://github.com/mastodon/mastodon/pull/32470/files
- Add user coverage, modify update sign in method - https://github.com/mastodon/mastodon/pull/32513/files
- Account pin improve - https://github.com/mastodon/mastodon/pull/32515/files
- Web hook coverage, light refactor, maybe bug fix? - https://github.com/mastodon/mastodon/pull/32516/files

## 🐳 Simple refactor/extract

Very lightweight refactor/move/prep/name type stuff (does touch app)...

- Prep for migration concern - https://github.com/mastodon/mastodon/pull/30115 / https://github.com/mastodon/mastodon/pull/30116
- Use `with_options` - https://github.com/mastodon/mastodon/pull/30847/files
- Ip block enum scopes - https://github.com/mastodon/mastodon/pull/31210/files
- Move constant to better home - https://github.com/mastodon/mastodon/pull/31217/files
- Announcement scopes - https://github.com/mastodon/mastodon/pull/31823/files
- EmailDomainBlock scopes - https://github.com/mastodon/mastodon/pull/31968/files
- Status visibility scopes - https://github.com/mastodon/mastodon/pull/32065/files
- CLI shell indent - https://github.com/mastodon/mastodon/pull/31969

## 🌝 Removals

Remove/delete various old/unused/deprecated/etc code...

- embed things - https://github.com/mastodon/mastodon/pull/32419
- imagemagick - https://github.com/mastodon/mastodon/pull/32330
- unused css - https://github.com/mastodon/mastodon/pull/32183
- old mailer images - https://github.com/mastodon/mastodon/pull/32088
- settings columns - https://github.com/mastodon/mastodon/pull/31971
- body class - https://github.com/mastodon/mastodon/pull/31842
- import model - https://github.com/mastodon/mastodon/pull/30345

## 🫒 Feedback needed

Needs a decision, but maybe that’s an easy decision?!...

- Put `log_action` after save - https://github.com/mastodon/mastodon/pull/31056/files
- ChangeLog pruning idea - https://github.com/mastodon/mastodon/pull/32563
- Standard base config idea? - https://github.com/mastodon/mastodon/pull/30830

## 🥂 Style project

Ongoing campaign to destroy the rubocop todo file, and/or otherwise keep cleaning up those metrics...

- Activate accidentally disabled cops -- [rails reversible migration](https://github.com/mastodon/mastodon/pull), [rails three state boolean](https://github.com/mastodon/mastodon/pull/30844)

## Extras at the bottom of this page just for run

|Image|Definition|
|-----|----------|
|![icegif-245](https://github.com/user-attachments/assets/b4524c6f-05a0-41a5-a069-fa961dfae3ff)|Elephant Tire|
