## When I open section 1a, I get an error "Failed to load ontology. WebVOWL runs in a local instance...".

If you open the OCI360 zip locally in your computer instead of through a web server, the CORS functionality of Chrome and Firefox will prevent it from automatically opening the onthology.
You can workaround this issue by manually uploading the json file:

![Picture 1](https://raw.githubusercontent.com/dbarj/repo_pics/master/oci360/WebVOWL_Issue_Pic_1.png)

![Picture 2](https://raw.githubusercontent.com/dbarj/repo_pics/master/oci360/WebVOWL_Issue_Pic_2.png)

**PS: You can optionally temporarily disable CORS:**
- In Firefox though "about:config" and change the __security.fileuri.strict_origin_policy__ from *true* to *false*.
- In Chrome, starting the browser passing the --disable-web-security parameter.

## My database tables are not getting populated even though the JSON ZIP is there.

- Ensure oci360_load_mode is unset before calling **@oci360.sql**.
- Check for any loading errors at **00009_oci360_0a_internal.log** file withing the output zip.
