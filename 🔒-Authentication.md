### Introduction

Authentication is used to create, validate, and log users into the app
<br>

> ##### Response status

<table>
   <th>Status</th>
   <th>Summary</th>

   <tr>
      <td>auth/invalid-token</td>
      <td>Firebase or session's token are invalid</td>
   </tr>
   <tr>
      <td>auth/email-unverified</td>
      <td>User personal email is unverified</td>
   </tr>
   <tr>
      <td>auth/invalid-username</td>
      <td>Requested username is already in use </td>
   </tr>
   <tr>
      <td>auth/user-not-signed-up</td>
      <td>User need to be signed up to make any request</td>
   </tr>
   <tr>
      <td>auth/expired-token</td>
      <td>Returned if the session (4w) or access token (1h) are expired</td>
   </tr>
</table>

> ##### Endpoints

<details>
   <summary>
      <code>POST</code>
      <code><b>/auth/sign-up</b></code>
   </summary><br>

>   <h4>Request</h4>
>
>   <h6>Body</h6>
>   <table>
>      <th><code>Name</code></th>
>      <th><code>Type</code></th>
>      <tr>
>         <td>username</td>
>         <td>string</td>
>      </tr>
>      <tr>
>         <td>interest</td>
>         <td>string[]</td>
>      </tr>
>      <tr>
>         <td>bday</td>
>         <td>number</td>
>      </tr>
>      <tr>
>         <td>pfp</td>
>         <td>string</td>
>      </tr>
>   </table>
>
>   <h6>Parameters</h6>
>   <code>None</code>
>
>   <h6>Headers</h6>
>   <code>Content-Type: application/json</code>
>
>   <h6>Authorization</h6>
>   <table>
>      <th><code>Type</code></th>
>      <th><code>Description</code></th>
>      <tr>
>         <td>Bearer</td>
>         <td>Firebase Auth JWT</td>
>      </tr>
>   </table>
>
>   <h4>Response</h4>
>   <code>{ success: true, jwt, username }</code>
>    <br><br>
>    <table>
>    <th><code>Name</code></th>
>    <th><code>Description</code></th>
>    <tr>
>    <td>jwt</td>
>    <td>Session JWT</td>
>    </tr>
>    <tr>
>    <td>username</td>
>    <td>Personal user logged username</td>
>    </tr>
>    </table>
</details>

<details>
   <summary>
      <code>GET</code>
      <code><b>/auth/sign-in</b></code>
   </summary><br>

>   <h4>Request</h4>
>
>   <h6>Body</h6>
>   <code>None</code>
>
>   <h6>Parameters</h6>
>   <code>None</code>
>
>   <h6>Headers</h6>
>   <code>Content-Type: application/json</code>
>
>   <h6>Authorization</h6>
>   <table>
>      <th><code>Type</code></th>
>      <th><code>Description</code></th>
>      <tr>
>         <td>Bearer</td>
>         <td>Firebase Auth JWT</td>
>      </tr>
>   </table>
>
>   <h4>Response</h4>
>   <code>{ success: true, jwt, username }</code>
>    <br><br>
>    <table>
>    <th><code>Name</code></th>
>    <th><code>Description</code></th>
>    <tr>
>    <td>jwt</td>
>    <td>Session JWT</td>
>    </tr>
>    <tr>
>    <td>username</td>
>    <td>Personal user logged username</td>
>    </tr>
>    </table>
</details>

<details>
   <summary>
      <code>POST</code>
      <code><b>/auth/sign-up/validate</b></code>
   </summary><br>

>   <h4>Request</h4>
>
>   <h6>Body</h6>
>   <table>
>      <th><code>Name</code></th>
>      <th><code>Type</code></th>
>      <tr>
>         <td>username</td>
>         <td>string</td>
>      </tr>
>      <tr>
>         <td>bday</td>
>         <td>number</td>
>      </tr>
>   </table>
>
>   <h6>Parameters</h6>
>   <code>None</code>
>
>   <h6>Headers</h6>
>   <code>Content-Type: application/json</code>
>
>   <h6>Authorization</h6>
>   <table>
>      <th><code>Type</code></th>
>      <th><code>Description</code></th>
>      <tr>
>         <td>Bearer</td>
>         <td>Firebase Auth JWT</td>
>      </tr>
>   </table>
>
>   <h4>Response</h4>
>   <code>{ success: true }</code>
</details>
