* What is the difference between between continuous integration and continuous delivery?

Continuous integration is the process of collaborating on a shared code base, merging disparate code changes into a version control system, and automatically creating and testing builds. 

Continuous delivery is Continuous delivery is the process of automatically deploying builds to nonproduction environments after the continuous integration process completes. 

In other words CDev exists after CI has been implemented, and CI is a group of people making changes, I.E. software patches or an updated code line that makes it cleaner, and CDev is when the changes will be sent out on pretty much on a test basis because it rolls out in a non-productive environment. In other words when the updated code finally gets delivered to a system it is a not yet a live change, but is an active change, and it is made up of any CI changes. CDev tends to be more automated than CI.

* What does continuous integration give programmers?

CI gives programmers the ability to make changes prior to having it run on an environment, usually this is virtual, and it allows other programmers to make changes too, it’s like the issue section or insights section of github. 

* What does continuous delivery allow programmers to do?

CDev is when all the changes are made, it gives programmers a chance to test the changes in a non critical environment like our cisco virtual servers and such.

* What does Automate end-to-end mean in this context?

It means that from when the change or process is identified and set to begin, there is no human interaction taking place. From start to finish the change or process occurs automatically. The first end being start, the last end being finish.

* What's the purpose of a dev, stage and prod server?
 
DEV is used for integrating updates from multiple developers, testing infrastructure changes, and checking for obvious failures. Development is used mostly by the technical staff and not by business types or end users. In the context of CI/CDev, the development environment may be created and reset multiple times per day. 

Stage is used for  manual and automated testing and for further vetting of changes and software updates. Some organizations call this the “test” environment. Testers, product owners, and other business stakeholders use the staging environment to review new features and bug fixes. Staging can also be used for penetration testing and other security checks. 

and Prod is used for implementing service for real users. The production environment usually includes extensive measures to ensure high performance and strong security. An outage in production is an all-hands-on-deck emergency that must be resolved immediately.

In other words Dev servers are typically a CI in practice, Stage servers are typically CDev in practice, and Prod servers are typically CDep in practice.

* What is environment parity?

It's when a fluke occurs in the production/live rollout or CDep in practice step, when a process or change that passed the lower stages of CI and CDev, fails on the Cdep or production/live rollout step. According to the book, "this type of difference among environments can cause unanticipated problems. A load balancer misconfiguration that didn’t matter in dev or stage may reveal a defect, or a database query that runs quickly in dev and stage might turn out to be far slower when applied to production-scale data." Environment parities happen when unanticipated problems occur from a change or process that should have passed the final phase which is production/live rollout, or the change or process can't work in the environment for strange reasons that don't make sense. 