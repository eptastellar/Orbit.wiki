### Introduction

Server Health is used to monitor the server and reactivate it in case it goes down.
<br>

> ##### Response status

> <code>None</code>

> ##### Endpoints

<details>
   <summary>
      <code>GET</code>
      <code><b>/</b></code>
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
>   <code>None</code>
>
>   <h4>Response</h4>
>   <code>{ success: true, uptime, platform, arch, node }</code>
>    <br><br>
>    <table>
>    <th><code>Name</code></th>
>    <th><code>Description</code></th>
>    <tr>
>    <td>uptime</td>
>    <td>Time since the process has been active</td>
>    </tr>
>    <tr>
>    <td>platform</td>
>    <td>Process platform, which can be Windows, MacOS or Linux</td>
>    </tr>
>    <tr>
>    <td>arch</td>
>    <td>CPU architecture</td>
>    </tr>
>    <tr>
>    <td>node</td>
>    <td>Node.js version</td>
>    </tr>
>    </table>
</details>
