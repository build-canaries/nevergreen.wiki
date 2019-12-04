You can find your *CCTray XML* at these locations for different CI servers

 CI Server | Location
 --------- | -----------------------------------------------------
 [Jenkins](https://jenkins.io/) | `/cc.xml`
 [Hudson](http://hudson-ci.org/) | `/cc.xml`
 [Travis CI](https://travis-ci.org/) | `/:ownername/:repositoryname/cc.xml`
 [GoCD](https://www.gocd.org/) | `/go/cctray.xml`
 [CircleCI](https://circleci.com/) | `/cc.xml?circle-token=:token`
 [TeamCity](https://www.jetbrains.com/teamcity/) | `/guestAuth/app/rest/cctray/projects.xml`
 [CruiseControl](http://cruisecontrol.sourceforge.net/) | `/cctray.xml`
 CruiseControl.rb | `/XmlStatusReport.aspx`
 CruiseControl.NET | `/XmlStatusReport.aspx`
 [Solano CI](https://ci.solanolabs.com/) | `/cc/:long_uuid_string/cctray.xml`
 [Semaphore CI](https://semaphoreci.com/) | `/api/v1/projects/:hash_id/cc.xml?auth_token=:auth_token&ccmenu=cc.xml`
 [Buildkite](https://buildkite.com/) | `/:organization-slug.xml?access_token=:token`
 [Drone](https://drone.io/) | `/api/badges/:owner/:name/cc.xml`
 [Wercker](http://wercker.com/) | `/api/v2/applications/:project-id/cc/build`
 [Gitlab CI](https://about.gitlab.com/product/continuous-integration/) | Not supported, but an [issue has been raised to add support](https://gitlab.com/gitlab-org/gitlab-ce/issues/26858)<br/>The open source tool [GitLab panorama](https://github.com/joblift/gitlab-panorama) could be used as a transformer
 [Concourse](https://concourse-ci.org/) | `/api/v1/teams/{team}/cc.xml`
 [Bamboo](https://www.atlassian.com/software/bamboo) | Not supported, but an [unsupported plugin exists](https://marketplace.atlassian.com/plugins/com.atlassian.plugins.bamboo.cctray.cctray-bamboo-plugin/server/overview) for the server.<br/>The (experimental) open source tool [Bamboo CCTray proxy](https://github.com/chadlwilson/bamboo_cctray_proxy) can be run alongside a NeverGreen local installation as a transformer to expose Bamboo builds in CCTray format at `/dashboard/cctray.xml`. 
[AppVeyor](https://www.appveyor.com/) | Not supported, but an [issue has been raised to add support](https://github.com/appveyor/ci/issues/67)
[Codeship](https://codeship.com/) | Not supported, but an [issue has been raised to add support](https://community.codeship.com/t/cctray-or-catlight-io-support-on-codeship-pro/6275)
[Codefresh](https://codefresh.io/) | Not supported?
[Buildbot](https://buildbot.net/) | Not supported?
[Buddy](https://buddy.works/) | Not supported?
[Buddybuild](https://www.buddybuild.com/) | `/v1/ccmenu?access_token=:api_token`
[Vexor](https://vexor.io/) | Not supported?
[AWS CodePipeline](https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html) | Not supported?<br/>The open source tool [aws-codepipeline-ccxml](https://github.com/subnova/aws-codepipeline-ccxml/tree/master) could be used as a transformer

Don't see your CI server on this list? Please help us out by adding an entry if it supports the CCTray XML format.