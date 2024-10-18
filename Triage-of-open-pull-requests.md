I have ~150 open PRs. It's really excessive. Someone should put a stop to this.

Here's some self-triage of all those open PRs -- attempting to put this vaguely in order of most quickly reviewable/decidable/mergeable. I have purposefully left completely off this list anything which is a feature change, complicated refactor, UI change (even small/simple), experimental/draft, etc.

## New coverage only

PRs which mainly add spec coverage, do not change or refactor existing coverage (maybe wording/layout changes, but no big shuffles), do not touch any app code, should be low risk...

AccountAlias validations - https://github.com/mastodon/mastodon/pull/31936/files

Preview endpoint specs - https://github.com/mastodon/mastodon/pull/32303/files

AP Likes/shares specs - https://github.com/mastodon/mastodon/pull/32305/files

Add appeal coverage - https://github.com/mastodon/mastodon/pull/32464/files

Add follow coverage - https://github.com/mastodon/mastodon/pull/32472/files

Add announcement coverage - https://github.com/mastodon/mastodon/pull/32481/files

Misc worker specs — https://github.com/mastodon/mastodon/pull/32541/files


## Coverage cleanup

Mix of cleanup/change/add/rename existing specs, but no changes at all to app...

### Controller to Request/System conversions

Controller to system convert - https://github.com/mastodon/mastodon/pull/32319/files

Controller to system convert - https://github.com/mastodon/mastodon/pull/32322/files

Controller to system convert - https://github.com/mastodon/mastodon/pull/32396/files

Controller to system - https://github.com/mastodon/mastodon/pull/32398/files

Convert controller to request spec - https://github.com/mastodon/mastodon/pull/32449/files

### Model spec validation coverage

Ip block validations - https://github.com/mastodon/mastodon/pull/32066/files

Simplify form/adminsettings spec - https://github.com/mastodon/mastodon/pull/32465/files

Simplify webauthn - https://github.com/mastodon/mastodon/pull/32466/files

Simplify preview card - https://github.com/mastodon/mastodon/pull/32469/files

Add coverage and simplify validation coverage for account - https://github.com/mastodon/mastodon/pull/32474/files

### Factory reductions

Factory reduce - https://github.com/mastodon/mastodon/pull/32311/files

Factory reduce - https://github.com/mastodon/mastodon/pull/32317/files

### Other

ProfileStories thing - https://github.com/mastodon/mastodon/pull/31164

*Note validations - https://github.com/mastodon/mastodon/pull/31792/files

body_json_types - https://github.com/mastodon/mastodon/pull/32064/files

Move regex specs - https://github.com/mastodon/mastodon/pull/32431/files

Move coverage to match location of functionality https://github.com/mastodon/mastodon/pull/32432/files

Clean up scheduled status spec - https://github.com/mastodon/mastodon/pull/32477/files

Add/improve report - https://github.com/mastodon/mastodon/pull/32478/files

Custom filter expand/improve - https://github.com/mastodon/mastodon/pull/32479/files

Subject in feed manager spec - https://github.com/mastodon/mastodon/pull/32486/files

establish_policy helper in spec - https://github.com/mastodon/mastodon/pull/32490/files

Validation simplify in account migration - https://github.com/mastodon/mastodon/pull/32494/files

Same, in cleanup policy - https://github.com/mastodon/mastodon/pull/32495/files

Same, domain allow - https://github.com/mastodon/mastodon/pull/32496/files


## Housekeeping

Non-code tidy up or organization stuff...

Rails 7.2 prep - https://github.com/mastodon/mastodon/pull/30579

Bundle version - https://github.com/mastodon/mastodon/pull/31995/files

Aggregate failures - https://github.com/mastodon/mastodon/pull/32059/files

Binstubs - https://github.com/mastodon/mastodon/pull/32335


## More coverage with SOME refactor

Mostly spec updates/additinos ... but some lightweight app refactor as well...

Tag display name - https://github.com/mastodon/mastodon/pull/31884/files

AccountPin - https://github.com/mastodon/mastodon/pull/31935/files

Controller to system convert, lightweight association refactor - https://github.com/mastodon/mastodon/pull/32318/files

Add coverage and use `tag.span` - https://github.com/mastodon/mastodon/pull/32405/files

Organize validation spec, model uniqueness change (maybe bug fix?) - https://github.com/mastodon/mastodon/pull/32470/files

Ip block validation spec, private method extract - https://github.com/mastodon/mastodon/pull/32471/files

Add user coverage, modify update sign in method - https://github.com/mastodon/mastodon/pull/32513/files

Account pin improve - https://github.com/mastodon/mastodon/pull/32515/files

Web hook coverage, light refactor, maybe bug fix? - https://github.com/mastodon/mastodon/pull/32516/files



## Simple refactor/extract

Very very lightweight refactor/move/prep/name type stuff (does touch app)...

Prep for migration concern - https://github.com/mastodon/mastodon/pull/30115 / https://github.com/mastodon/mastodon/pull/30116

Use `with_options` - https://github.com/mastodon/mastodon/pull/30847/files

Ip block enum scopes - https://github.com/mastodon/mastodon/pull/31210/files

Move constant to better home - https://github.com/mastodon/mastodon/pull/31217/files

Announcement scopes - https://github.com/mastodon/mastodon/pull/31823/files

EmailDomainBlock scopes - https://github.com/mastodon/mastodon/pull/31968/files

Status visibility scopes - https://github.com/mastodon/mastodon/pull/32065/files

CLI shell indent - https://github.com/mastodon/mastodon/pull/31969


# Feedback needed

Needs a decision, but maybe that’s an easy decision?!...

Put log_action after save - https://github.com/mastodon/mastodon/pull/31056/files

ChangeLog idea - https://github.com/mastodon/mastodon/pull/32563

