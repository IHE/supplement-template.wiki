This process that works today, might not work tomorrow. History proves this breaks often.

The formal process that HL7 uses will evolve, and that evolution will likely break things
* [HL7 Process+for+Publishing+a+FHIR+IG](https://confluence.hl7.org/display/FHIR/HL7+Process+for+Publishing+a+FHIR+IG)

Here is pseudo-code (shell code) for what seems to work

# For the very first time you are publishing an IG

Given you have an IG named "test-ig", in the XXX IHE domain, and it is at version "0.1.0"

1. make local clones of the **IHE** fhir-ig-history-template https://github.com/IHE/fhir-ig-history-template
  `git clone https://github.com/IHE/fhir-ig-history-template.git`
2. make **fork** of ig-registry and clone that branch locally
  `git clone https://github.com/FHIR/ig-registry.git`
3. build your IG as normal
  `_genonce`
4. build your IG for publication
  `_genonce -publish https://profiles.ihe.net/XXX/test-ig/0.1.0`
5. prepare a folder as if it was your web site
>   1. First time, this is just a folder that is empty `mkdir www`
>   1. else, grab everything for your IG as current publications github repo --> https://github.com/IHE/publications
6. copy-recursively ../fhir-ig-history-template/* www/
7. prepare your package-list.json and put into the website directory (keep revision controlled in root of your github)
  - it needs to properly identify your release
  - documentation on package-list.json https://confluence.hl7.org/display/FHIR/FHIR+IG+PackageList+doco
  - copy package-list.json www
    - overwrite the package-list.json that exists 
8. create publish.ini; (keep revision controlled in root of your github)
```
  [website]
  style=fhir.layout
  server=apache
  url=https://profiles.ihe.net/XXX/test-ig
  org=Testing
  no-registry=1

  [feeds]
  package=package-feed.xml
  publication=publication-feed.xml
```
  - copy publish.ini www
9. copy your build output to the website directory, overwriting
  - copy-recursively output/* www/
10. make a directory for this version and copy the output there too
  - mkdir www/0.1.0
  - copy-recursively output/* www/0.1.0/
11. do some more publisher magic
  - java -jar input-cache/publisher.jar -publish-update -folder www -registry ../ig-registry/fhir-ig-list.json
  - confirm the build found your IG
  - "Y" to continue
  - make sure it succeeded. (note there is a known IOException in the dist-hist)
12. copy the whole www website into the proper place in the `publications` repo for the profiles.ihe.net --> the Publications repo https://github.com/IHE/publications
13. add your version specific sub-folder to the `robots.txt` at the root of `profiles.ihe.net`. This prevents searches (e.g., google) from recommending anything other than formal publication folder. --> https://github.com/IHE/publications
14. add to the `fhir/package-feed.xml` the `\<item\>` from your `www/package-feed.xml` (the IG build creates this package-feed.xml). This enables simplifier IG registry to detect your new IG content.
15. follow the publications process for quality checks and publication. (Any quality check failures, likely require changes to the IG build)
  - This must be done in concert with Mary.
16. update appropriate domain `index.html` to reference properly the new release
17. Commit all updates back to `publications` repo as necessary. 
18. When no further changes happen, then Mary will `filezilla` the content over to `profiles.ihe.net` web site
19. tag the `publications` repo 
20. commit IG project changes to the IG project github repo
21. tag the IG project repo with this version details -- https://github.com/IHE/publications/wiki/Revision-Management
22. update the IG project to the next minor version and back to ci-build, and commit that to github. This prepares the ci-build as different than the release.
23. commit the changes to `ig-registry` to your fork and create pull-request to HL7 authorities

# history
This was transcribed from discussion on [zulip chat](https://chat.fhir.org/#narrow/stream/179252-IG-creation/topic/IG.20publication.3A.20registry.20.26.20history)

Alternate script https://confluence.hl7.org/pages/viewpage.action?pageId=104580055
