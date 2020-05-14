[testpypi]: https://testpypi.python.org/pypi
[travis]: https://travis-ci.com/cytoscape/cy-communitydetection
[ReadTheDocs]: https://cdaps.readthedocs.io
[rstninja]: http://rst.ninjs.org/


This page describes creation of a new release for CyCommunityDetection

**NOTE: THESE INSTRUCTIONS ARE FOR DOING A RELEASE ONLY AND NOT FOR REGULAR COMMITS**

### NOTE: Releases should be done from **master** branch. 

# Testing

Before deploy verify code is working by invoking:

```Bash
make coverage
```
The above command runs the unit tests and calculates code coverage of the unit tests.  

```Bash
 make test
````
All tests should pass

```Bash
make lint
```
Lint should not complain (oops)


# Integration testing

Create jar by running ``make install``

Using jar built run tests in this [Test plans](Test-plans) to verify correct behavior of CDAPS

# Committing code

Before doing a release, the code must be assigned a new [version](Versioning-scheme), committed to github, and tagged in the github repo.  

First run **git tag** to find the latest version.  Pick the next highest version number.  The tags in github start with **v** because versions cannot start with numeric value.  

**git tag example:**

```Bash
$ git tag
v0.2.0
v0.3.0
v0.4.0
```

**NOTE:** Versions should adhere to this [scheme](Versioning-scheme)

Be sure to update the `version` in **pom.xml**.  Omit the **v** when setting the version in the file.

Commit the above changes and push to **master**:

```Bash
git commit -m 'message...' pom.xml
git push origin master
```

# Tagging code

Now tag source with version:

```Bash
git tag -a v0.4.0 -m 'Information describing release'
```

Don't worry if you screw up you can add commit more changes, push those changes and then perform **git tag** adding -f flag for change the tag (Warning: don't do this if you have pushed the tag which is the next step)

Push the tag to github:

```Bash
git push origin v0.4.0
```

# Verify unit tests pass on [travis][travis]

Click on this link [travis][travis] and verify unit tests are passing for the new version committed in the previous step. If not fix issues and start over at the top.

The tag should be visible from github now.  If not something is wrong.

# Create distributable jar

From cy-community-detection source tree generate the jar file

```Bash
make clean test install
```
Under **jar/** will be files such as these:

```Bash
$ ls target/*.jar
target/cy-community-detection-1.10.0.jar
```

# Documenting release on github

**Be sure to add release notes to docs/WhatsNew.rst file in source tree and be sure the text is in restructured text format otherwise it will fail to render on [ReadTheDocs][ReadTheDocs]. To check text [paste it into this site][rstninja]** or run `make docs` to build the documentation locally.

1. From https://github.com/cytoscape/cy-community-detection click on **releases** link.
1. Click on the **Draft a new release** button. 
1. In the **Tag version** field select the version set above.
1. Enter a release title and describe changes in release copying notes put into **docs/WhatsNew.rst**.
1. Attach jar created above to release via the **Attach binaries** link on the page.
1. Click publish release.

# Deploy to Cytoscape App Store

1. Visit: http://apps.cytoscape.org/apps/cycommunitydetection

1. Click on **Editor Actions** button and then click on **Submit a New Release**

1. Upload jar created above

1. Choose **No** when asked about exposing API

1. Back on http://apps.cytoscape.org/apps/cycommunitydetection 
   Add docs/WhatsNew.rst release notes to the **Release History**

**NOTE:** The above requires one to have editor access for CyCommunityDetection App

Once the above is done verify deploy was successful by closing and reopening Cytoscape. Try installing app via **App Manager**
