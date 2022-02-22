This process that works today, might not work tomorrow. History proves this breaks often.

The formal process that HL7 uses will evolve, and that evolution will likely break things
* [HL7 Process+for+Publishing+a+FHIR+IG](https://confluence.hl7.org/display/FHIR/HL7+Process+for+Publishing+a+FHIR+IG)

Here is pseudo-code (shell code) for what seems to work

Given you have a target IG named "test-ig", in the XXX IHE domain, and it is at version "0.1.0"

0. delete fhir build caches in your {user}/.fhir folder. 

1. make local clone of the target github repo (e.g. test-ig)
  * if you already have a clone, make sure it is up-to-date (git pull)
  * if you previously had built it locally, delete all folders created by builds (input-cache, output, temp, template, fsh-generated)

2. make local clones of the **IHE** fhir-ig-history-template https://github.com/IHE/fhir-ig-history-template
```
  git clone https://github.com/IHE/fhir-ig-history-template.git
```
  * if you already have a clone, make sure it is up-to-date (git pull)

3. make **fork** of ig-registry and clone that **fork** locally
```
  $ git clone https://github.com/FHIR/ig-registry.git
```
  * if you already have a fork, make sure it is up-to-date in addition to your local clone of that fork.

4. update the publisher tooling in your target IG clone. Both Sushi and Publisher need to be up-to-date. Update sushi using npm install as shown below. Update the publisher using _updatePublisher and answering "y" (second question you should also answer "y")
```
  $ npm install -g fsh-sushi
  $ _updatePublisher
```

5. build your target IG as normal 
  * make sure the `version` and `releaseLabel` are correct - (i.e., sushi-config.yaml, or the IG .xml if not using sushi)
```
  _genonce
```

6. build your IG for publication
```
  _genonce -publish https://profiles.ihe.net/XXX/test-ig/0.1.0
```

7. prepare a folder as if it was your web site
>   1. First time, this is just a folder that is empty `mkdir www`
>   1. else, grab everything for your IG as current publications github repo --> https://github.com/IHE/publications

8. copy-recursively the contents of the clone from #2 above **IHE** ../fhir-ig-history-template/* www/

9. prepare your package-list.json and put into the website directory (keep this file revision controlled in root of your github)
  - it needs to properly identify your release
  - documentation on package-list.json https://confluence.hl7.org/display/FHIR/FHIR+IG+PackageList+doco
  - copy package-list.json www
  - overwrite the package-list.json that exists 

10. create publish.ini; (keep this file revision controlled in root of your github)
```
  [website]
  style=fhir.layout
  server=apache
  url=https://profiles.ihe.net/XXX/test-ig
  org=IHE
  no-registry=1

  [feeds]
  package=package-feed.xml
  publication=publication-feed.xml
```
  - copy publish.ini www

11. copy your build output to the website directory, overwriting
  - copy-recursively output/* www/

12. make a directory for this version and copy the output there too
  - mkdir www/0.1.0
  - copy-recursively output/* www/0.1.0/

13. do some more publisher magic
```
  java -jar input-cache/publisher.jar -publish-update -folder www -registry ../ig-registry/fhir-ig-list.json
```
  - confirm the build found your IG
  - "Y" to continue
  - make sure it succeeded. (note there is a known IOException in the dist-hist)

14. copy the whole www website into the proper place in the `publications` repo for the profiles.ihe.net --> the Publications repo https://github.com/IHE/publications

15. add your version specific sub-folder to the `robots.txt` at the root of `profiles.ihe.net`. This prevents searches (e.g., google) from recommending anything other than formal publication folder. --> https://github.com/IHE/publications

16. add to the `fhir/package-feed.xml` the `\<item\>` from your `www/package-feed.xml` (the IG build creates this package-feed.xml). This enables simplifier IG registry to detect your new IG content.

17. follow the publications process for quality checks and publication. (Any quality check failures, likely require changes to the IG build)
  - This must be done in concert with Mary.

18. update appropriate domain `index.html` to reference properly the new release

19. Commit all updates back to `publications` repo as necessary. 

20. When no further changes happen, then Mary will `filezilla` the content over to `profiles.ihe.net` web site

21. tag the `publications` repo 

22. commit IG project changes to the IG project github repo

23. tag the IG project repo with this version details -- https://github.com/IHE/publications/wiki/Revision-Management

24. update the IG project to the next minor version and back to ci-build, and commit that to github. This prepares the ci-build as different than the release.

25. commit the changes to `ig-registry` to your fork and create pull-request to HL7 authorities. **Note** look for the IGs you are adding, there might be old and now improper entries for original PDF versions.

# history
This was transcribed from discussion on [zulip chat](https://chat.fhir.org/#narrow/stream/179252-IG-creation/topic/IG.20publication.3A.20registry.20.26.20history)

Alternate script https://confluence.hl7.org/pages/viewpage.action?pageId=104580055

TODO: Grahame would prefer we use -go-publish, but I can't get that working 
