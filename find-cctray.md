You can find your *CCTray XML* at these locations for different CI servers

 CI Server           | Location
 ------------------- | -----------------------------------------------------
 Jenkins             | `/cc.xml`
 Hudson              | `/cc.xml`
 Travis CI           | `/:ownername/:repositoryname/cc.xml`
 GoCD                | `/go/cctray.xml`
 CircleCI            | `/cc.xml?circle-token=:token`
 TeamCity            | `/guestAuth/app/rest/cctray/projects.xml`
 CruiseControl.rb    | `/XmlStatusReport.aspx`
 CruiseControl       | `/cctray.xml`
 CruiseControl.NET   | `/XmlStatusReport.aspx`
 Solano CI           | `/cc/:long_uuid_string/cctray.xml`
 Semaphore CI        | `/api/v1/projects/:hash_id/cc.xml?auth_token=:auth_token&ccmenu=cc.xml`
 Buildkite           | `/:organization-slug.xml?access_token=:token`
 Drone               | `/api/badges/:owner/:name/cc.xml`
 Wercker             | `/api/v2/applications/:project-id/cc/build`
 Gitlab CI           | Does not support cctray.xml but an [issue has been raised to add support](https://gitlab.com/gitlab-org/gitlab-ce/issues/26858)
 Concourse           | Does not support cctray.xml but an [issue has been raised to add support](https://github.com/concourse/concourse/issues/438)
 Bamboo              | Does not natively support cctray.xml but an [unsupported plugin exists](https://marketplace.atlassian.com/plugins/com.atlassian.plugins.bamboo.cctray.cctray-bamboo-plugin/server/overview)
AppVeyor             | Does not support cctray.xml but an [issue has been raised to add support](https://github.com/appveyor/ci/issues/67)
Codeship             | Does not support cctray.xml but an [issue has been raised to add support](https://community.codeship.com/t/cctray-or-catlight-io-support-on-codeship-pro/6275)

Don't see your CI server on this list? Please help us out by adding an entry if it supports the CCTray XML format.