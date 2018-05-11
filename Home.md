# Welcome to the GradeMe Wiki

## Classes

<dl>
<dt><a href="#GradingEnvironment">GradingEnvironment</a></dt>
<dd><p>Create student test containers with the same grading environment</p>
</dd>
</dl>

## Members

<dl>
<dt><a href="#jwt">jwt</a></dt>
<dd><p>This file is responsible for authenticating user requests
using JSON Web Tokens.</p>
<p>TODO</p>
</dd>
<dt><a href="#db">db</a></dt>
<dd><p>Use this script to initialize the database with some sample data.</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#authChecker">authChecker()</a></dt>
<dd><p>Authenticates the user, redirecting them to /login if not logged in.
Middleware function, to be called before every route.
Important: this also makes the logged-in user&#39;s information available to all routes.</p>
</dd>
<dt><a href="#sendCookie">sendCookie(res, userid)</a></dt>
<dd><p>Creates and sends a jwt token to the user as a cookie.</p>
</dd>
<dt><a href="#authenticateUser">authenticateUser(res, email, password)</a> ⇒ <code>Boolean</code></dt>
<dd><p>Authenticates a user using their email and password.
If authentication passes, sends a cookie to the user.</p>
</dd>
<dt><a href="#getUser">getUser(userid)</a> ⇒ <code>User</code></dt>
<dd><p>Returns the user associated with this id, or null if none exist.</p>
</dd>
<dt><a href="#getCourses">getCourses(userid, instructor, admin)</a></dt>
<dd><p>Retrieves the list of courses this user belongs to.</p>
</dd>
<dt><a href="#getAssignments">getAssignments(courseid, showhidden)</a> ⇒ <code>Array.&lt;Assignment&gt;</code></dt>
<dd><p>Retrieves the list of assignments belonging to a course.</p>
</dd>
<dt><a href="#belongsToCourse">belongsToCourse(courseid, userid, instructor)</a> ⇒ <code>Boolean</code></dt>
<dd><p>Determines whether a user belongs to a specific course.</p>
</dd>
<dt><a href="#isCourseInstructor">isCourseInstructor(courseid, instructorid)</a></dt>
<dd><p>Checks if a course has the specified instructor</p>
</dd>
<dt><a href="#copyFile">copyFile(source, target)</a></dt>
<dd><p>Copies a file from source to target.</p>
</dd>
<dt><a href="#flushUploads">flushUploads()</a></dt>
<dd><p>Empties the uploads folder.</p>
</dd>
<dt><a href="#createCourse">createCourse(courseid)</a> ⇒ <code>String</code></dt>
<dd><p>Creates a course directory, returning its path.
This directory is designed to store default presets for assignments made in this course.</p>
</dd>
<dt><a href="#createAssignment">createAssignment(assignid)</a> ⇒ <code>String</code></dt>
<dd><p>Creates an assignment directory. This is used to store assignment variables, such as
the Dockerfile, Makefile, and test script. It also stores a directory, /submissions,
with all of the student submissions made to this assignment.</p>
</dd>
<dt><a href="#createSubmission">createSubmission(submission, submissionid, assignid, courseid, submissiontype)</a> ⇒ <code>String</code></dt>
<dd><p>Create a submission file. Typically submitted by a student.</p>
</dd>
<dt><a href="#saveSpec">saveSpec(assignid, spec, spectype)</a> ⇒</dt>
<dd><p>Moves a newly uploaded spec from /uploads to the associated assignment directory.
PUBLICLY AVAILABLE.</p>
</dd>
<dt><a href="#saveAssignmentFile">saveAssignmentFile(assignid, uploadpath, filename)</a> ⇒</dt>
<dd><p>Moves a newly uploaded file from /uploads to the associated assignment directory.
NOT PUBLICLY AVAILABLE.</p>
</dd>
<dt><a href="#getUserID">getUserID()</a></dt>
<dd><p>Returns current userid.</p>
</dd>
<dt><a href="#isAuthenticated">isAuthenticated(req)</a> ⇒ <code>User</code></dt>
<dd><p>Checks if the user is authenticated. If so, returns the user&#39;s db entry.</p>
</dd>
</dl>

<a name="GradingEnvironment"></a>

## GradingEnvironment
Create student test containers with the same grading environment

**Kind**: global class  

* [GradingEnvironment](#GradingEnvironment)
    * [new GradingEnvironment(envArchive, assignmentId)](#new_GradingEnvironment_new)
    * [.buildImage(onProgress)](#GradingEnvironment+buildImage)
    * [.containerize(srcArchive, userId)](#GradingEnvironment+containerize) ⇒ <code>Promise</code>

<a name="new_GradingEnvironment_new"></a>

### new GradingEnvironment(envArchive, assignmentId)

| Param | Type | Description |
| --- | --- | --- |
| envArchive | <code>String</code> | Tar file with Dockerfile & grading scripts |
| assignmentId | <code>Number</code> | Uniquely identifies the image we build |

<a name="GradingEnvironment+buildImage"></a>

### gradingEnvironment.buildImage(onProgress)
Creates an image encapsulating the grading environment

**Kind**: instance method of [<code>GradingEnvironment</code>](#GradingEnvironment)  

| Param | Type | Description |
| --- | --- | --- |
| onProgress | <code>function</code> | Called with progress descriptions (optional) |

<a name="GradingEnvironment+containerize"></a>

### gradingEnvironment.containerize(srcArchive, userId) ⇒ <code>Promise</code>
Create a container environment with submitted code

**Kind**: instance method of [<code>GradingEnvironment</code>](#GradingEnvironment)  
**Returns**: <code>Promise</code> - Resolves to a GradingContainer  

| Param | Type | Description |
| --- | --- | --- |
| srcArchive | <code>String</code> | Tarball containing student source code |
| userId | <code>Number</code> | Identifier representing the student |

<a name="jwt"></a>

## jwt
This file is responsible for authenticating user requests
using JSON Web Tokens.

TODO

**Kind**: global variable  
<a name="db"></a>

## db
Use this script to initialize the database with some sample data.

**Kind**: global variable  
<a name="authChecker"></a>

## authChecker()
Authenticates the user, redirecting them to /login if not logged in.
Middleware function, to be called before every route.
Important: this also makes the logged-in user's information available to all routes.

**Kind**: global function  
<a name="sendCookie"></a>

## sendCookie(res, userid)
Creates and sends a jwt token to the user as a cookie.

**Kind**: global function  

| Param | Type |
| --- | --- |
| res | <code>Response</code> | 
| userid | <code>Number</code> | 

<a name="authenticateUser"></a>

## authenticateUser(res, email, password) ⇒ <code>Boolean</code>
Authenticates a user using their email and password.
If authentication passes, sends a cookie to the user.

**Kind**: global function  
**Returns**: <code>Boolean</code> - Are the username and password valid?  

| Param | Type | Description |
| --- | --- | --- |
| res | <code>Response</code> |  |
| email | <code>String</code> |  |
| password | <code>String</code> | The plaintext password. |

<a name="getUser"></a>

## getUser(userid) ⇒ <code>User</code>
Returns the user associated with this id, or null if none exist.

**Kind**: global function  

| Param | Type |
| --- | --- |
| userid | <code>String</code> | 

<a name="getCourses"></a>

## getCourses(userid, instructor, admin)
Retrieves the list of courses this user belongs to.

**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| userid | <code>String</code> |  |  |
| instructor | <code>Boolean</code> | <code>false</code> | Is the user an instructor? |
| admin | <code>Boolean</code> | <code>false</code> | Is the user an admin? |

<a name="getAssignments"></a>

## getAssignments(courseid, showhidden) ⇒ <code>Array.&lt;Assignment&gt;</code>
Retrieves the list of assignments belonging to a course.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| courseid | <code>String</code> |  |
| showhidden | <code>Boolean</code> | Show hidden courses? |

<a name="belongsToCourse"></a>

## belongsToCourse(courseid, userid, instructor) ⇒ <code>Boolean</code>
Determines whether a user belongs to a specific course.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| courseid | <code>String</code> |  |
| userid | <code>String</code> |  |
| instructor | <code>Boolean</code> | Is this user an instructor? |

<a name="isCourseInstructor"></a>

## isCourseInstructor(courseid, instructorid)
Checks if a course has the specified instructor

**Kind**: global function  

| Param | Type |
| --- | --- |
| courseid | <code>String</code> | 
| instructorid | <code>String</code> | 

<a name="copyFile"></a>

## copyFile(source, target)
Copies a file from source to target.

**Kind**: global function  

| Param | Type |
| --- | --- |
| source | <code>String</code> | 
| target | <code>String</code> | 

<a name="flushUploads"></a>

## flushUploads()
Empties the uploads folder.

**Kind**: global function  
<a name="createCourse"></a>

## createCourse(courseid) ⇒ <code>String</code>
Creates a course directory, returning its path.
This directory is designed to store default presets for assignments made in this course.

**Kind**: global function  
**Returns**: <code>String</code> - Path to the new course.  

| Param | Type |
| --- | --- |
| courseid | <code>String</code> | 

<a name="createAssignment"></a>

## createAssignment(assignid) ⇒ <code>String</code>
Creates an assignment directory. This is used to store assignment variables, such as
the Dockerfile, Makefile, and test script. It also stores a directory, /submissions,
with all of the student submissions made to this assignment.

**Kind**: global function  
**Returns**: <code>String</code> - Path to the new assignment.  

| Param | Type |
| --- | --- |
| assignid | <code>String</code> | 

<a name="createSubmission"></a>

## createSubmission(submission, submissionid, assignid, courseid, submissiontype) ⇒ <code>String</code>
Create a submission file. Typically submitted by a student.

**Kind**: global function  
**Returns**: <code>String</code> - Path to the new file.  

| Param | Type | Description |
| --- | --- | --- |
| submission | <code>String</code> | Pathname to the uploaded submission (typically in /uploads). |
| submissionid | <code>String</code> |  |
| assignid | <code>String</code> |  |
| courseid | <code>String</code> |  |
| submissiontype | <code>String</code> | File type of the submission. |

<a name="saveSpec"></a>

## saveSpec(assignid, spec, spectype) ⇒
Moves a newly uploaded spec from /uploads to the associated assignment directory.
PUBLICLY AVAILABLE.

**Kind**: global function  
**Returns**: Path to the new spec.  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| assignid | <code>String</code> |  |  |
| spec | <code>String</code> |  | Path to the uploaded spec. |
| spectype | <code>String</code> | <code>pdf</code> | Filetype of the new spec. |

<a name="saveAssignmentFile"></a>

## saveAssignmentFile(assignid, uploadpath, filename) ⇒
Moves a newly uploaded file from /uploads to the associated assignment directory.
NOT PUBLICLY AVAILABLE.

**Kind**: global function  
**Returns**: Path to the new file.  

| Param | Type | Description |
| --- | --- | --- |
| assignid | <code>String</code> |  |
| uploadpath | <code>String</code> | Path to the newly uploaded file. |
| filename | <code>String</code> | The filename in the assignment directory. TODO: Sanitize this. |

<a name="getUserID"></a>

## getUserID()
Returns current userid.

**Kind**: global function  
<a name="isAuthenticated"></a>

## isAuthenticated(req) ⇒ <code>User</code>
Checks if the user is authenticated. If so, returns the user's db entry.

**Kind**: global function  

| Param | Type |
| --- | --- |
| req | <code>Request</code> | 

