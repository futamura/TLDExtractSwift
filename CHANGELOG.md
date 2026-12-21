# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- The bundled Public Suffix List is refreshed. Added: `*.2na.am`, `*.prairielearn-user-content.com`, `fastedge.app`, `fj.kg`, `gcorecdn.com`, `kliv.site`, `kz.ci`, `mailerpage.io`, `nippy.site`, `prod.enter.pro`, `pvf.cc`, `solidres.page`, `staging.wordsmithmcpcontent.com`, `subscribepage.io`, `uncld.dev`, `wordsmithmcpcontent.com`, `xyz.ci`. Removed: `xihuan` — no parent suffix is left to fall back to, so `parse` now returns `nil` for hosts under it.
- The bundled Public Suffix List is refreshed. Added: `*.airoapp.ai`, `*.host.cloud`, `*.shared.atlassian-3p-us-gov-mod.com`, `*.shared.atlassian-3p.com`, `*.shared.atlassian-isolated-3p.com`, `agental.site`, `agric.bw`, `aiwebinfra.app`, `atoms.world`, `bg5.net`, `blacktops.app`, `blacktops.page`, `bonto.page`, `deed.page`, `deepdynamic.space`, `entrypages.net`, `eureka.zone`, `faable.link`, `freshasite.com`, `fs.kg`, `fusebase.site`, `greybull.site`, `hostney.app`, `hostney.cloud`, `infusion-ai.cloud`, `ipdisk.co.kr`, `iptime.org`, `is-a.si`, `lambforge.app`, `me.bw`, `mythex.app`, `onhomemade.com`, `phronusercontent.com`, `pub.atoms.world`, `pymaia.app`, `relumesite.ai`, `runable.site`, `runable.tech`, `shipstatic.com`, `shop.bw`, `sites.aspirethemes.com`, `softr.app`, `spheron.live`, `staticrun.app`, `strw.app`, `tnas.online`, `wirechunk.site`, `xport.free`, `xport.host`, `xport.sh`. Removed: `adimo.co.uk`, `diadem.cloud`, `leapcell.app`, `leapcell.dev`, `leapcell.online`, `mircloud.host`, `mircloud.us` — hosts under a removed rule now parse as registrable domains under its parent suffix.
- The bundled Public Suffix List is refreshed. Added: `*.hercules.cloud`, `*.litng.ai`, `*.loop32.app`, `*.xver.run`, `1sol.pk`, `abasthan.app`, `api.myxclade.com`, `applippli.site`, `apps.aos.qa.quanticxusercontent.com`, `apps.aos.quanticxusercontent.com`, `artifen.site`, `bigscoots-staging.com`, `brainerce.app`, `c-om.kr`, `c-om.us`, `cans.page`, `digicompute.dev`, `draftbit.dev`, `draftbit.page`, `dyn.ninja`, `editor-canvas-dev.weweb.app`, `editor-canvas.weweb.app`, `elf.site`, `ferrite.run`, `flypod.page`, `foundable.app`, `framersandbox.com`, `frmr.app`, `hidns.cc`, `html2site.com`, `kgdrop.com`, `lifedb.host`, `mysoftr.app`, `myxclade.com`, `nanou.page`, `pdaspace.cz`, `preview.vekrunapp.com`, `production.weweb.app`, `skyscribe.site`, `staging.weweb.app`, `suddn.page`, `threadedstack.dev`, `visordeploy.com`, `zite.so`, `zzo.kr`. `strw.app` gives way to `*.strw.app`: it now parses as a registrable domain, and every label directly under it is a public suffix. Removed: `hercules-app.com` — hosts under a removed rule now parse as registrable domains under its parent suffix.
- The bundled Public Suffix List is refreshed. Added: `*.sbox.sh`, `agent37.app`, `ap-southeast-2.convex.cloud`, `ap-southeast-2.convex.site`, `apac.smithbox.dev`, `apps.mistral.run`, `aws.smithbox.dev`, `azure.smithbox.dev`, `bbroot.com`, `bot.cd`, `ca-central-1.convex.cloud`, `ca-central-1.convex.site`, `cloud.mistral.run`, `codigate.app`, `ctfd.io`, `ee.cd`, `eu.smithbox.dev`, `eu.vesence.app`, `frame.awenusercontent.com`, `frmr.build`, `frmr.link`, `frmr.run`, `getadri.app`, `here-apps.io`, `hosting.agentlab.run`, `int.yt`, `is.here.io`, `l.cd`, `lancert.dev`, `lumi.ing`, `mydoo.page`, `neolo.app`, `on.spaceapp.dev`, `onamp.dev`, `shipo.dev`, `smithbox.dev`, `thefusebase.app`, `unrent.page`, `us.vesence.app`, `usercontent.me`, `var.re`, `vesence.app`, `wolkie.dev`, `wwxx.uk`, `zz.ac`. Removed: `ntdll.top` — hosts under a removed rule now parse as registrable domains under its parent suffix.
- The bundled Public Suffix List is refreshed. Added: `app.layerbase.tech`, `bkk1.xverstorage.com`, `codara.cloud`, `cutveysites.com`, `kk5.uk`, `layerbase.tech`, `liveme.page`, `localhost.cc`, `mazeusercontent.co`, `meetsurge.page`, `onakuru.app`, `one9x.app`, `path.build`, `plurabase.app`, `rigaway.app`, `statikcms.app`, `tun.unrent.page`, `uk.app`, `withamp.app`. Removed: `1kapp.com`, `appchizi.com`, `applinzi.com`, `mircloud.ru`, `nett.to`, `sinaapp.com`, `vipsinaapp.com`, `wafflecell.com` — hosts under a removed rule now parse as registrable domains under its parent suffix.

## [5.0.0] - 2026-11-23

### Changed

- **Breaking:** Raised the minimum deployment targets to macOS 12, iOS 15, tvOS 15 and watchOS 9 (visionOS stays at 1.0). These are the lowest versions Xcode 27 builds for. Apps that need the older targets can stay on 4.x.
- Requires PunycodeSwift 5.0.0 or later, which raised its minimum deployment targets to the same versions.

## [4.0.8] - 2026-11-23

### Changed

- The bundled Public Suffix List is refreshed. `juniper` is no longer a rule, and since it was a top-level rule there is no parent suffix to fall back to: `parse` now returns `nil` for hosts under it, such as `www.juniper`, instead of reporting `juniper` as their top-level domain.
- The bundled Public Suffix List is refreshed. Added: 5 rules under `elasticbeanstalk.com`, `amazonlightsail.com` and a `*.<region>.cs.amazonlightsail.com` wildcard for 19 regions, `auth.ap-east-2.amazoncognito.com`, `auth.ap-southeast-6.amazoncognito.com`, `retool.app`. The 26 individual rules under `replit.dev`, and `replit.dev` itself, are replaced by the wildcards `*.replit.dev` and `*.teams.replit.dev`. Hosts under the former rules, such as `x.archer.replit.dev`, parse as before, but `replit.dev` is now a registrable domain under `dev`, and every label directly under it is a public suffix: `foo.replit.dev` now has no root domain, and `a.foo.replit.dev` is its own root domain.
- The bundled Public Suffix List is refreshed. Added: `consent-portal.bedrock-agentcore.<region>.amazonaws.com` for 22 regions, 39 Naver Cloud object storage rules under `ncloudstorage.com`, `fin-ncloudstorage.com`, `gov-ncloudstorage.com`, `ncpstorage.com` and `ncloud.com` (such as `kr.object.ncloudstorage.com` and `s3-website.kr.object.ncloudstorage.com`), `*.airflow.ap-southeast-7.on.aws`, `transfer-webapp.ap-east-2.on.aws`, `transfer-webapp.ap-southeast-6.on.aws`, `transfer-webapp.eusc-de-east-1.on.amazonwebservices.eu`. Removed: `gitapp.si`, `knightpoint.systems`, `perspecta.cloud` — hosts under a removed rule now parse as registrable domains under its parent suffix.
- The bundled Public Suffix List is refreshed. Added: `*.ztna-dingtalk.com`. Removed: `aliases121.com`, `oya.to` — hosts under a removed rule now parse as registrable domains under its parent suffix.
- The bundled Public Suffix List is refreshed. Added: `*.apps.grok.bot`, `*.pages.grok.bot`, `abyme.dev`, `ad.vn`, `agilevibes.app`, `ap.vn`, `app.amba.host`, `apps.devs.ai`, `auth.lovable.app`, `bearly.sh`, `cdn.amba.host`, `ceero.site`, `cloud.modelence.app`, `cloudzyro.app`, `co.fo`, `com.fo`, `crbts.app`, `ddns.ge`, `dns.army`, `dns.navy`, `docsflowy.site`, `fn.amba.host`, `ginta.page`, `go.amba.host`, `gov.de`, `linkyhost.page`, `loc.cc`, `manus.space`, `medusajs.site`, `modelence.app`, `mymagic.page`, `myoxypages.com`, `ninjaneer-sites.com`, `omgs.page`, `on.vn`, `pagelemon.dev`, `prod.page`, `reliantlabs.dev`, `reliantpreview.dev`, `rwx.run`, `sail.box`, `sandbox.modelence.app`, `sanity.run`, `sanity.studio`, `ship.place`, `sites.reliantlabs.dev`, `sliplane.app`, `sm.run`, `space.fast`, `terramind.io`, `v6.army`, `v6.navy`, `v6.rocks`, `vibekit.page`, `view.fast`, `voati.host`, `wz.io`, `wz.org`, `xwx.me`. Removed: `imagine-proxy.work`, `imagine.diy` — hosts under a removed rule now parse as registrable domains under its parent suffix. Removed: `helsinki` — no parent suffix is left to fall back to, so `parse` now returns `nil` for hosts under it.

### Fixed

- `parse` now applies the longest matching rule, as the Public Suffix List specifies. It used to take the first matching wildcard in list order and to skip normal rules whenever a wildcard matched, so a host under a wildcard nested inside another one was parsed against the shorter rule whenever that rule came first: `y.x.teams.replit.dev` reported `teams.replit.dev` as its top-level domain instead of `x.teams.replit.dev`, and the same went for hosts under `*.r.cloud.int.apple`, which `*.cloud.int.apple` shadowed. The bundled list has no normal rule longer than a wildcard that matches it, so the second half changes nothing today. `quick: true` is unaffected, since it only ever consults normal rules.

## [4.0.7] - 2026-10-05

### Changed

- The bundled Public Suffix List is refreshed. Added: `*.azure.databricksapps.com`, `aws-gov.databricksapps.us`, `aws.databricksapps.com`, `gcp.databricksapps.com`, `glideos.app`, `iqhs.pl`, `site.hosting-cluster.nl`, `site.webhosting.be`.

## [4.0.6] - 2026-09-23

### Added

- Maintainer tooling: `update-psl.py` now writes the changelog entry for a refresh. It diffs the bundled list against the freshly downloaded one as sets of rules, so a rule that only moved is not reported, collapses a parent suffix that gained five or more rules into a single count, and appends one bullet under **Unreleased**. `test_update_psl.py` covers the diff, the grouping, the rendering and the changelog surgery without touching the network, and the refresh workflow runs it before the download.

### Changed

- The bundled Public Suffix List is refreshed. `alpha-myqnapcloud.com` and `dev-myqnapcloud.com` are no longer rules, so hosts under them now parse as registrable domains under `com`. `ai.studio`, `cloud.run`, `*.compute.herokuapp.com`, `hosted-by-files.com` and `surge.sh` are added.

## [4.0.5] - 2026-09-08

### Changed

- The bundled Public Suffix List is refreshed. `xnbay.com`, `u2.xnbay.com`, `u2-local.xnbay.com`, `demo.datacenter.fi` and `paas.datacenter.fi` are no longer rules, so hosts under them now parse as registrable domains under `com` and `fi`. Seventy-one regional `<region>-01.azurewebsites.net` rules and the `*.p.azurewebsites.net` wildcard are added, along with `*.eth.limo`, `*.eth.link`, `*.builtwithrocket.new`, `canva-code.cn`, `opencloud.me`, `rocketpreview.app`, `tmp.now` and `ia.bo`.

## [4.0.4] - 2026-09-01

### Changed

- The bundled Public Suffix List is refreshed. `aivencloud.com` is no longer a rule of its own, so the bare host now parses as a registrable domain under `com`; the `*.aivencloud.com` wildcard is unchanged. `claudeusercontent.com` and `frame.claudeusercontent.com` are added.

### Fixed

- Maintainer tooling: the performance measurements no longer fail the Linux test job. Apple's XCTest treats a relative standard deviation over its 10% limit as information when no baseline is recorded, but swift-corelibs-xctest fails the test and offers no API to relax the limit, so a single slow iteration on a shared runner turned the build red. On Linux the blocks now run once untimed, which keeps the assertions inside them - the only coverage the extraction paths have - while giving up only the timing. This had already cost a week of Public Suffix List updates, since the weekly refresh workflow gates its pull request on `swift test` in a Linux container.
- Maintainer tooling: the simulator test jobs retry once when `xcodebuild` aborts with exit code 134, which the simulator does during teardown after every test has already run. Any other non-zero status still fails the job immediately.

## [4.0.3] - 2026-08-22

### Added

- Maintainer tooling: `CLAUDE.md` records how the two simulator CI flakes present and how to tell them apart, and why `.spi.yml` changes take up to a day to show on the Swift Package Index page. The lint job gains the `timeout-minutes` the other jobs already had.

### Removed

- The hardcoded "Language: Swift 5.9" README badge. It duplicated the Swift Package Index Swift version badge, which reports the versions the package actually builds against instead of a number kept up to date by hand.

### Fixed

- The author line on the Swift Package Index page reads as a sentence again. SPI renders `metadata.authors` from `.spi.yml` verbatim, without the "Written by" prefix and full stop it adds to the line it derives from the commit history, so the value now carries them itself.

## [4.0.2] - 2026-08-21

### Added

- A weekly workflow that refreshes the bundled Public Suffix List, runs the test suite against the new data, and opens a pull request when it changed.
- Swift Package Index listing, with an `.spi.yml` that has SPI build and host the DocC documentation alongside the GitHub Pages site and sets the author line shown on the package page. The README gains the SPI Swift version and platform compatibility badges.

### Changed

- The bundled Public Suffix List is refreshed. `public_suffix_list_frozen.dat` and the `SPM_PSL` literal had not been regenerated since August 2024, so `useFrozenData: true` was resolving against a two-year-old list; `update-psl.py` now writes all three bundled copies from a single download.
- `update-psl.py` requires Python 3 (the Python 2 branch is gone) and reports any rule it cannot punycode instead of failing silently.

### Fixed

- Maintainer tooling: the `set_version` / `bump_version` fastlane lanes accept `version:` / `type:` arguments and fail without a TTY instead of silently leaving the version untouched, and the version format check is anchored so that values such as `1a2b3` are rejected instead of written to the project.

## [4.0.1] - 2026-08-18

### Changed

- Carthage: the Punycode dependency in the Cartfile is raised to 4.0, and the resolved version is updated to PunycodeSwift 4.0.1.

### Fixed

- Framework builds set `APPLICATION_EXTENSION_API_ONLY`, so linking the framework from an app extension no longer emits a "not safe for use in application extensions" warning ([#10](https://github.com/futamura/TLDExtractSwift/issues/10)). Not applicable to SPM consumers.

### Removed

- The Xcode script build phases that reformatted sources and regenerated the bundled Public Suffix List on every build. Builds no longer mutate the working tree (and no longer emit script-sandboxing warnings); refresh the bundled list explicitly with `python update-psl.py`.
- Leftover SwiftLint and Hound configuration (linting is enforced via swift-format) and the obsolete `.swift-version` file.

## [4.0.0] - 2026-08-18

### Added

- Linux support, verified by CI (`swift build` / `swift test` on the official Swift container).
- GitHub Releases are now created automatically when a version tag is pushed.
- `CI Success` aggregate check for branch protection.
- Community files: `CHANGELOG.md`, `CONTRIBUTING.md`, `SECURITY.md`, issue and PR templates.

### Changed

- **Breaking**: `Package.swift` requires swift-tools 5.9 (Xcode 15 or later for SPM consumers) and declares explicit platforms: macOS 10.13, iOS 12, tvOS 12, watchOS 4, visionOS 1.
- **Breaking**: the PunycodeSwift dependency is raised to 4.0 (`.upToNextMajor(from: "4.0.0")`), which adds the URL-aware `idnaEncodedURL` / `idnaDecodedURL` API.
- Product bundle identifiers renamed from `com.gumob.*` to `dev.futamura.*`, completing the account rename.
- CI runs on pushes and pull requests to `main` and `develop`, on current macOS runner images, resolving simulator destinations at runtime.
- API documentation migrated from jazzy to DocC, built and deployed to GitHub Pages by CI; the generated site is no longer tracked in the repository. New URL: <https://futamura.github.io/TLDExtractSwift/documentation/tldextractswift/>.
- Releasing is now a separate tag-triggered workflow that verifies the tag against the project version before publishing. Version tags are immutable.
- Development tooling: Ruby 3.4 / Bundler 2.7, gems updated to clear all outstanding Dependabot alerts.

### Fixed

- The README example that applied `idnaEncoded` to a full URL (which mangles the scheme into the first label) now encodes the host component correctly ([#8](https://github.com/futamura/TLDExtractSwift/issues/8)).

### Deprecated

- Carthage support is best-effort and no longer CI-verified.

### Removed

- CocoaPods publishing: 3.0.0 is the last version available as the `TLDExtractSwift` pod (the trunk becomes read-only on 2026-12-02 anyway). Later versions are distributed via Swift Package Manager (and Carthage on a best-effort basis). The podspec, the pod lint CI job, and the trunk push in the release workflow are removed.

## [3.0.0] - 2024-08-28

### Added

- watchOS and visionOS support.

### Changed

- **Breaking**: Module renamed from `TLDExtract` to `TLDExtractSwift` to resolve a namespace conflict between the module and its main class ([apple/swift#56573](https://github.com/apple/swift/issues/56573)). Update your imports: `import TLDExtractSwift`.
- Raised deployment targets: macOS 10.13, iOS 12.0, tvOS 12.0.
- Dropped Swift 4 support.

## [2.1.1] - 2024-08-23

### Changed

- Aligned platforms and dependencies in `Package.swift` with the podspec.
- Project maintenance: CI and dependency updates.

## [2.1.0] - 2020-06-24

### Added

- Swift Package Manager support, including an embedded Public Suffix List snapshot for SPM builds.

### Changed

- Tooling and CI maintenance (SwiftLint, gems, CocoaPods lint settings).

## [2.0.0] - 2019-08-09

### Added

- Swift 5 support.
- tvOS support (tvOS 11 and earlier included).

## [1.0.1] - 2018-11-21

### Fixed

- Documentation and packaging fixes.

## [1.0.0] - 2018-11-21

### Added

- Initial release: extraction of root domain, top-level domain, second-level domain, and subdomain from URLs and hostnames using the Public Suffix List, with IDNA support.

[Unreleased]: https://github.com/futamura/TLDExtractSwift/compare/5.0.0...HEAD
[5.0.0]: https://github.com/futamura/TLDExtractSwift/compare/4.0.8...5.0.0
[4.0.8]: https://github.com/futamura/TLDExtractSwift/compare/4.0.7...4.0.8
[4.0.7]: https://github.com/futamura/TLDExtractSwift/compare/4.0.6...4.0.7
[4.0.6]: https://github.com/futamura/TLDExtractSwift/compare/4.0.5...4.0.6
[4.0.5]: https://github.com/futamura/TLDExtractSwift/compare/4.0.4...4.0.5
[4.0.4]: https://github.com/futamura/TLDExtractSwift/compare/4.0.3...4.0.4
[4.0.3]: https://github.com/futamura/TLDExtractSwift/compare/4.0.2...4.0.3
[4.0.2]: https://github.com/futamura/TLDExtractSwift/compare/4.0.1...4.0.2
[4.0.1]: https://github.com/futamura/TLDExtractSwift/compare/4.0.0...4.0.1
[4.0.0]: https://github.com/futamura/TLDExtractSwift/compare/3.0.0...4.0.0
[3.0.0]: https://github.com/futamura/TLDExtractSwift/compare/2.1.1...3.0.0
[2.1.1]: https://github.com/futamura/TLDExtractSwift/compare/2.1.0...2.1.1
[2.1.0]: https://github.com/futamura/TLDExtractSwift/compare/2.0.0...2.1.0
[2.0.0]: https://github.com/futamura/TLDExtractSwift/compare/1.0.1...2.0.0
[1.0.1]: https://github.com/futamura/TLDExtractSwift/compare/1.0.0...1.0.1
[1.0.0]: https://github.com/futamura/TLDExtractSwift/releases/tag/1.0.0
