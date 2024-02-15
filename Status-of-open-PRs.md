As of 2024-02-09 I have ~~92~~ ~~98~~ 105 open PRs - https://github.com/mastodon/mastodon/pulls/mjankowski

## Finishing mini-projects

PRs which are very much along the lines of something which has already been approved/merged before and is just continuing to do more of that:

- Fix remaining haml-lint issues - https://github.com/mastodon/mastodon/pull/28680 - this is the last in a series of a bunch which do basically the same thing.
- Finish move of api controller to request specs
  - https://github.com/mastodon/mastodon/pull/28956
  - https://github.com/mastodon/mastodon/pull/29004
  - https://github.com/mastodon/mastodon/pull/29006

## Small/easy ready for merge

PRs which (in my opinion!) are either small/quick improvements, and should be almost entirely unobjectionable, or if there are issues, it's most likely around minor style/naming things which I could quickly incorporate -- or, if they are undesirable for whatever reason, that should be quick to establish and I can close them.


- Add normalizes - https://github.com/mastodon/mastodon/pull/27602
- CLI options checks - https://github.com/mastodon/mastodon/pull/28028
- Route cleanup
  - https://github.com/mastodon/mastodon/pull/28104
  - https://github.com/mastodon/mastodon/pull/28107
- Status associations concern - https://github.com/mastodon/mastodon/pull/28114
- Misc scopes PRs:
  - https://github.com/mastodon/mastodon/pull/28144
  - https://github.com/mastodon/mastodon/pull/28147
  - https://github.com/mastodon/mastodon/pull/28155
  - https://github.com/mastodon/mastodon/pull/28156
  - https://github.com/mastodon/mastodon/pull/28157
  - https://github.com/mastodon/mastodon/pull/28873
  - https://github.com/mastodon/mastodon/pull/28913
- Add bin/dev - https://github.com/mastodon/mastodon/pull/28242
- Account concerns (suspension, silence, sensitize)
  - https://github.com/mastodon/mastodon/pull/28351
  - https://github.com/mastodon/mastodon/pull/28865
  - https://github.com/mastodon/mastodon/pull/28866
- Format lint fix - https://github.com/mastodon/mastodon/pull/28364
- DRY up oauth spec - https://github.com/mastodon/mastodon/pull/28360
- CLI/domains coverage - https://github.com/mastodon/mastodon/pull/28369
- Tiny private method pull out - https://github.com/mastodon/mastodon/pull/28475
- Coverage on reporting classes - https://github.com/mastodon/mastodon/pull/28736
- Route with_options cleanup - https://github.com/mastodon/mastodon/pull/28914
- Spec lint fixes:
  - https://github.com/mastodon/mastodon/pull/29005
  - https://github.com/mastodon/mastodon/pull/29104
  - Linked PRs from https://github.com/mastodon/mastodon/pull/29139

## Needs feedback

Work that is probably close to ready or at least moving in a desired direction, but needs slightly more involved thought and feedback...

- Stoplight - https://github.com/mastodon/mastodon/pull/28366 - ready to go?
- Simplify FetchLinkCardService - https://github.com/mastodon/mastodon/pull/27784
- Simplify FetchRemoteStatusService - https://github.com/mastodon/mastodon/pull/27795
- Add missing indexes - https://github.com/mastodon/mastodon/pull/27461
- Support `autoload_lib` feature - https://github.com/mastodon/mastodon/pull/27556 - plus linked PRs from there
- CSP generation improvement - https://github.com/mastodon/mastodon/pull/27650
- Flatware on CI - https://github.com/mastodon/mastodon/pull/27663
- Misc API errors/base class PRs
- Misc API pagination PRs
- Capybara/rspec features/system config PRs - https://github.com/mastodon/mastodon/pull/27732#issuecomment-1893537779

## Ongoing work

Things in some state of draft or not quite ready state that does not need review and is waiting on upstream or for me to do more things, etc....

- Sidekiq update - https://github.com/mastodon/mastodon/pull/25988 - waiting on namespace feedback
- Chewy/ES update - https://github.com/mastodon/mastodon/pull/26399 - waiting on upstream gem support/release
- Ruby 3.3 update - https://github.com/mastodon/mastodon/pull/28013 - waiting on upstream 3.3.1 release, possible memory issue fix
- devise-two-factor update - https://github.com/mastodon/mastodon/pull/28325 - migration work in progress
