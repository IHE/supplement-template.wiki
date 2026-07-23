This process that works today, might not work tomorrow. History proves this breaks often. 

The formal process that HL7 uses will evolve, and that evolution will likely break things
* [HL7 Process+for+Publishing+a+FHIR+IG](https://confluence.hl7.org/display/FHIR/HL7+Process+for+Publishing+a+FHIR+IG) - how HL7 does it
* [HL7 Maintaining a FHIR IG Publication](https://confluence.hl7.org/display/FHIR/Maintaining+a+FHIR+IG+Publication) - some additional info
* [Elliot Silver explanation](https://www.argentixinfo.com/ig/howtopub/index.html)

Here is pseudo-code (shell code) for what seems to work

Given you have a target IG named "test-ig", in the XXX IHE domain, and it is at version "0.1.0"

1. Delete fhir build caches in your {user}/.fhir folder. 
  * might need to clean out the %TEMP% and %TMP%

2. Make local clone of the target github repo (e.g., test-ig)
  * if you already have a clone, make sure it is up-to-date (git pull) - make sure on Main/Master
  * if you previously had built it locally, delete all folders created by builds 
    * `input-cache`, `output`, `temp`, `template`, `fsh-generated`, etc

3. Update the publisher tooling in your target IG clone. Both Sushi and Publisher need to be up-to-date. Update sushi using npm install as shown below. Update the publisher using _updatePublisher and answering "y" (second question you should also answer "y")
```
  $ npm install -g fsh-sushi
  $ _updatePublisher
```

4. Set project specific release fields **(this should be done by authors/co-chairs before submitting for release)**
  * i.e., sushi-config.yaml, or the IG .xml if not using sushi (e.g., for the FormatCode repo)
  * the `id` must be of the format ihe.{domain}.{project}
    * where this is all lowercase
	* where domain is the acronym for your domain
	* where project usually is the acronym for your project
  * the `canonical` must be of the format https://profiles.ihe.net/{Domain}/{Project}
    * must be `https:`, not `http:`
    * where the canonical can be mixed case, but must be the same case everywhere
	* where Domain is often the uppercase acronym for the domain (e.g. ITI, PCC, RAD)
	* where Project is often the uppercase acronym for the project (e.g. ATNA, mCSD, PDQm, MHD)
  * the `name` is usually the id with '_' replacing the '.', and using mixed case.
  * the `releaseLabel` 
    * public-comment will need to be `ballot`
    * trial-implementation will be `trial-use`
    * Continuous Integration build is `ci-build`
    * final-text (normative) will be `release`
  * `status` must be `active`
  * the `date` should be the date you intend to be formal publication date (leave date unspecified and it will be the date you build the publication)
    * after publication the date should be set back to not specified
  * the `version` may be in semver format
    * note that any version with a '-' in it will not be recognized as a formal release.
	* the postfix is typically used to indicate releases leading up to the version specified
	  * so `1.1.1-comment` is read as the public-comment release that will eventually become 1.1.1. 
    * after publication the version should be incremented at the patch level and postfixed with `-current`	 
  * any dependency on other IGs should be version specific (e.g., BALP-publish locally first, does not need to be ftp'd)
  * the `ig.ini` should be using a the released version of the IHE template (i.e., NOT `current`)
    * `template = ihe.fhir.template` (if different, ask author/co-chairs why)

5. prepare your `publication-request.json` -- (formerly package-list.json, which has been retired) 
  - "sequence": "Publication",
  - keep this file revision controlled in root of the project github
  - documentation on [publication-request.json](https://confluence.hl7.org/display/FHIR/IG+Publication+Request+Documentation) - **to be done by authors/co-chairs**
 
6. build your target IG as normal (past procedures would have also used the `-publish`, this is not needed now)
```
  _genonce 
```
 
7. If you have a publish.ini in the project, delete it. This is no longer used with -go-publish.

8. Make local clones of the **HL7** fhir-ig-history-template https://github.com/HL7/fhir-ig-history-template
```
  git clone https://github.com/HL7/fhir-ig-history-template.git
```
  * if you already have a clone, make sure it is up-to-date (git pull)

9. Make **fork** of ig-registry and clone that **fork** locally
```
  $ git clone https://github.com/FHIR/ig-registry.git
```
  * if you already have a fork, make sure it is up-to-date in addition to your local clone of that fork (sync fork then pull on local clone).

10. Make a local clone of the **IHE** publications repository https://github.com/IHE/publications
  - this is the staging and revision control for the https://profiles.ihe.net
  - if you previously had a clone, make sure it is fully updated
  - you might need to create an empty ig-build-zips folder if one does not exist

11. Create a local branch on the `publications` local clone repository
  - this helps with managing failures during the build, as you will need to revert to previous if anything goes wrong in the next step
  - in TortoisGit - Right click --> TortoisGit --> Create Branch...
  - the name of the branch is not too important. I tend to use my lastname-{project} 

12. If this is a new IG, then you need to edit the `publications/publish-setup.json` and add to the `layout-rules` the details for this new IG.

13. Do publisher magic 
  - Execute this from the project folder (not the Publication repo) -- i.e., why `-source .`
  - The paths you give to the publisher need to be full paths. It does not support relative paths (e.g., can't say '..\ig-registry') *This is a bug that might eventually be fixed.*
  - The example below shows using full paths to the four repos mentioned above. Adjust as you might need.
```
java -Dfile.encoding-UTF-8 -jar input-cache\publisher.jar -go-publish -source {path to source IG project} -web C:\Users\johnm\git\publications -temp C:\Users\johnm\temp -registry C:\Users\johnm\git\ig-registry\fhir-ig-list.json -history C:\Users\johnm\git\fhir-ig-history-template -templates C:\Users\johnm\git\publications\templates
```
  - make sure it succeeded 
  - make sure it updated the destination project folder as expected (root and version folders)
  - make sure it updated the destination fhir\package-feed.xml
  - make sure it updated the destination fhir\publication-feed.xml
  - check that publication-feed.xml has all of the packages to be published indicated (e.g., building an R5 IG, and wanting the .r4 package also published)

** If any error happened... you will need to revert completely the publications repo, and delete the version folder where new files were added **  

14. Add your version specific sub-folder to the `robots.txt` at the root of `profiles.ihe.net`. This prevents searches (e.g., google) from recommending anything other than formal publication folder. --> https://github.com/IHE/publications

15. Follow the publications process for quality checks and publication. (Any quality check failures, likely require changes to the IG build)
  - This must be done in concert with Mary.

16. Update appropriate domain `index.html` to reference properly the new release, or version folder for public-comments

17. Commit all updates back to `publications` repo as necessary. 

18. When no further changes happen, then Mary will `filezilla` the content over to `profiles.ihe.net` web site
  - Make sure to copy the robots.txt, fhir/package-feed.xml, fhir/publications-feed/xml, domain index, and the whole project folder. (For format code, the entire project folder.)
  - other changes should also be moved over as the publications repo will be tagged
  
19. Tag the `publications` repo including high level why the release. 
  - Best Practice is to use the mailchimp notice of the release as the text of the tag, and include the URL to the Mailchimp as it is a persistent URL.
  - https://github.com/IHE/publications/wiki/Revision-Management

20. Commit IG project changes to the IG project github repo. Usually just the version and release tagging updates.

21. Tag the IG project repo with these version details -- https://github.com/IHE/publications/wiki/Revision-Management

22. Update the IG project to the next patch version (third digit) and back to ci-build, and commit that to github. This prepares the ci-build as different than the release.
  * i.e., sushi-config.yaml, or the IG .xml if not using sushi (like for FormatCode)
  * the `releaseLabel` will need to be `ci-build`
  * comment out the `date` (leave date unspecified and it will be the date you build the publication)
  * the `version` go to the next patch number, and add `-current`
  * any dependency should change to `current`

23. commit the changes to `ig-registry` to your fork and create pull-request to HL7 authorities. **Note** look for the IGs you are adding, there might be old and now improper entries for original PDF versions.

24. redirect links to the former PDF to the new IG folder

25. make sure there is a [Profiles page on the http://wiki.ihe.net](https://wiki.ihe.net/index.php/Profiles). This wiki listing is referenced in the ISO standard for the IHE process.

# history
- March 2022 -- moved to using go-publish. Which automates much, but does require things be setup perfectly.
- October 2022 -- changed to direct use of HL7 history template, with IHE customizations in publications repo

This was transcribed from discussion on [zulip chat](https://chat.fhir.org/#narrow/stream/179252-IG-creation/topic/IG.20publication.3A.20registry.20.26.20history)

Alternate script https://confluence.hl7.org/pages/viewpage.action?pageId=104580055

