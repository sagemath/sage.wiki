This page keeps public information about the infrastructure of the SageMath organization.
Question mark means that the information is not confirmed, please edit if you know more. 

# Current services

## [GitHub organization](https://github.com/sagemath/sage/wiki/Infrastructure:-GitHub-organization)
* main service: maintenance of [github.com/sagemath](https://github.com/sagemath)
* managers (as of 2025-02): @roed314, @saraedum, @fchapoton, @haraldschilly, @jhpalmieri, @jplab, @nthiery, @vbraun, @williamstein 

## GitHub donations 
* main service: maintenance of [github.com/sponsors/sagemath](https://github.com/sponsors/sagemath)
* managers (as of 2024-06): @dimpase, @haraldschilly

## [GitLab organization](https://github.com/sagemath/sage/wiki/Infrastructure:-GitLab-organization)
* main service: maintenance of [gitlab.com/sagemath](https://gitlab.com/sagemath)
* managers (as of 2024-06): @roed.math, @dimpase, @embray, @fchapoton2, @harald.schilly, @saraedum, @defeo, @master.sage, @nthiery, @slel, @videlec

## OpenCollective donations
* main service: maintenance of [opencollective.com/sage_math](https://opencollective.com/sage_math)
* managers (as of 2024-06): @dimpase, @haraldschilly

## [PyPI](https://github.com/sagemath/sage/wiki/Infrastructure:-PyPI)
* main service: maintenance of projects deployed to the Python Package Index (PyPI)

## [DockerHub organization](https://github.com/sagemath/sage/wiki/Infrastructure:-DockerHub-organization)
* main service: maintenance of [hub.docker.com/u/sagemath](https://hub.docker.com/u/sagemath/)
* managers (as of 2024-06): @saraedum, @mkoeppe, @soehms, sagemath-admins-private@googlegroups.com

## [netlify](https://github.com/sagemath/sage/wiki/Infrastructure:-netlify)
* main service: maintenance of docs deployed to [sagemath.netlify.app](https://sagemath.netlify.app/)
* managers (as of 2025-01): @kwankyu

## [Google Groups](https://github.com/sagemath/sage/wiki/Infrastructure:-Google-Groups)
* main service: maintenance of mailing groups in https://groups.google.com

## zulipchat
* main service: maintenance of [sagemath.zulipchat.com](https://sagemath.zulipchat.com/)
* managers (as of 2024-06): @roed

## Discourse
* test only, created in 2024-06
* main service: maintenance of [sagemath-test.discourse.group](https://sagemath-test.discourse.group/) 
* managers: @mkoeppe, @dimpase

## NumFOCUS
* [application](https://github.com/sagemath/sage/wiki/NumFOCUS) created in April 2024
* contacts: @mkoeppe, @kwankyu

## [gitpod.io](https://gitpod.io/)
* manager (as of 2024-06): @tobiasdiez (see https://gitpod.io/members) 

## Social networks
* [Facebook](https://www.facebook.com/Sage-Math-26593144945/) admin: @schilly 
* [Twitter/X](https://twitter.com/sagemath) admin: schilly 
* [LinkedIn](https://www.linkedin.com/groups/2010654/profile) admin: @schilly 
* [Mastodon](https://mathstodon.xyz/@sagemath) admin: @dimpase

## Domain name: sagemath.org
* registrant: @was
* admin: @was, @schilly
* tech contact: @was, @schilly

## Email for sagemath.org 
* as of 2024-06, hosted at sagemath.openbsd.amsterdam; sagemath-billing@sagemath.org forwarding
* admin: [@dimpase](mailto:dima@sagemath.org)
* tech contact: @dimpase

## macOS Apple Silicon box
* in operation since 2022
* admin: @wstein

## [ask.sagemath.org](https://ask.sagemath.org)
* purpose: webserver where users can get support
* hosted at: [LIPN (CS lab)](https://lipn.univ-paris13.fr/), University Paris North (Villetaneuse)
* contact: ~~sage-askbot-admin@googlegroups.com~~ (rejects mail as of 2024-06)
* admin: tmonteil
* local sage dev: tmonteil
* technology used: unprivileged LXC, debian, nginx, uwsgi, postgesql, askbot
* issues : upgrade askbot to further versions is pretty painful (broken database migration scripts)
* formerly hosted at: [Ohio State University](https://www.osu.edu/) (thanks !)
  * resources needed: database on a separate VM, 2GB RAM, 10GB disk
  * admin: niles, tmonteil
  * local tech contact: David Alden, Josh Carroll
  * technology used: ubuntu, nginx, uwsgi, postgesql, askbot
  * there are two machines : ask-sagemath and ask-sagemath-db
* Migration discussion (2024-06): https://groups.google.com/g/sage-devel/c/9uX5j4x1Nsg, https://ask.sagemath.org/question/78069/migrating-asksagemathorg-to-discourse/


## backup
* purpose: keep the data of various services in a separate place
* hosted at: [Mathematics lab](https://www.math.u-psud.fr/?lang=fr), Université Paris Sud (Orsay)
* technology used: debian, rsync, cron
* resources needed: 1TB disk
* admin: tmonteil, slelievre
* local sage dev: slelievre
* local tech contact: Mathilde Rousseau
* currently keeping a daily backup of :
  * https://ask.sagemath.org
  * https://wiki.sagemath.org

## [doc.sagemath.org](https://doc.sagemath.org), [planet.sagemath.org](https://planet.sagemath.org), [www.sagemath.org](https://www.sagemath.org)
* purpose: on-line browsable documentation + web homepage
* hosted at: github.io ([sagemath/documentation](https://github.com/sagemath/documentation), [sagemath/planet](https://github.com/sagemath/planet/tree/gh-pages), [sagemath/sagemath.github.io](https://github.com/sagemath/sagemath.github.io))
* technology used: proprietary
* resources needed: 0 CPU, 0 RAM, 0 DISK
* admin: everyone who is on the github group for sagemath
* contact: schilly for the website

## [build.sagemath.org](http://build.sagemath.org)
* purpose: distribute and gathers automatic binary building on volunteer's machines
* hosted at: University of Washington
* technology used: ubuntu, nginx; using using the continuous integration framework of http://buildbot.net/
* resources needed: ?CPU ?RAM ?DISK
* admin/contact: vbraun
* provides buildbot workers: Jan Groenewald (as of 2024-06)

## rsync.sagemath.org
* purpose: the seed for mirrors, see [MirrorNetwork](https://wiki.sagemath.org/MirrorNetwork) for more details
* hosted at: University of Washington
* technology used: rsync
* resources needed:
   * CPU 1 core
   * RAM 2-3 GB (mostly for caching when calculating hashes)
   * DISK enough for all sage files (50+ GB)
* admin: schilly
* contact: schilly

## [sagecell.sagemath.org](https://sagecell.sagemath.org), [aleph.sagemath.org](http://aleph.sagemath.org)
* purpose: allow embedding sage computations within a webpage
* hosted at:
  * Google Compute Engine (Council Bluffs, Iowa, USA)
* technology used: production installation requires a dedicated server (either physical or virtual)
* resources needed:
  * RAM: 32GB recommended for smooth operation
  * CPU: the more the better for handling spikes in load and allowing parallel interacts, but any will do if necessary
  * DISK: must have BTRFS at least for /var/lib/lxc, SSD is preferable, 150GB or more
* admin: novoselt
* contact: novoselt

## [wiki.sagemath.org](https://wiki.sagemath.org)
* [#33725](https://github.com/sagemath/sage/issues/33725): Migrate wiki.sagemath.org to more suitable places
* hosted at: [LIPN (CS lab)](https://lipn.univ-paris13.fr/), University Paris North (Villetaneuse)
* contact: sagemath-admins@googlegroups.com
* admin: tmonteil
* local sage dev: tmonteil
* technology used: unprivileged LXC, debian, nginx, certbot, uwsgi, moinmoin, jsmath, docutils
* formerly hosted at: cloud.google.com
* database of user accounts used to be synced from trac (incron); as of 2024-06, managed manually, see https://wiki.sagemath.org/#About_this_wiki

## [trac.sagemath.org](https://trac.sagemath.org)
* static site serving redirects to GitHub, https://github.com/sagemath/trac.sagemath.org

## [old.files.sagemath.org](http://old.files.sagemath.org/src-old/)
* has the old stable releases
* are the old development tarballs are still archived somewhere?
* hosted at: UW. Other places are the mirrors of it.
* contact: schilly, vbraun
* admin: ohanar?
* https://groups.google.com/g/sage-devel/c/GYKHtknK-CA

# Defunct services

Mark which services still need to find a new home, with the system requirements and the deadline.

## sagenb.org
* purpose: public notebook,
* state: end of life; redirects to [CoCalc](https://cocalc.com/)
* volunteers to provide worksheets back to the users: dimpase, tmonteil, vdelecroix

## sageb0t
* purpose: turn pull requests on GitHub into trac tickets
* contact: robertwb

## zulip.sagemath.org
* purpose: chat system
* state: has been replaced by and redirects to https://sagemath.zulipchat.com/

## git.sagemath.org, patchbot.sagemath.org
* purpose: development tools
* state: has been replaced by using GitHub for development

## files.sagemath.org, fileserver.sagemath.org
* purpose: main files, spkgs, and backup of "other" files
* what's at files.sagemath.org is *exactly* rsync.sagemath.org::sage
* hosted at: UW. Other places are the mirrors of it.
* contact: schilly, vbraun
* admin: ohanar?
