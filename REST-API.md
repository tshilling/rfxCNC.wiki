# RESTful API Usage
## Server

***
## Engine
<table>
<tr>
<td>
End Point
</td>
<td>
`http://<localIP>/api/keepalive`
</td>
</tr>
<tr>
<td>
Parameters
</td>
<td>
None
</td>
</tr>
<tr>
<td>
Returns
</td>
<td>
<div>JSON</div> 
<table>
<tr>
<th>
Key
</th>
<th>
Format
</th>
<th>
Note
</th>
</tr>
<tr>
<td>
status
</td>
<td>
String of 32 characters, each either a "0" or "1" for each bit
</td>
<td>
See status bit meaning
</td>
</tr>
<tr>
<td>
time
</td>
<td>
String value of 64bit counter
</td>
<td>
Caution: Rolls over every 50 days
</td>
</tr>
</table> 
</td>
</tr>
</table>


## Other