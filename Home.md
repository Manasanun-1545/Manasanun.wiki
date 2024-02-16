<html>
<body>
<!--StartFragment--><h1>API Request</h1>
<p>The code facilitates observation scheduling on the Thai Robotic Telescope (TRT) through an API request. Here's a breakdown of what it does:</p>
<h3><strong>1. Import crucial packages</strong></h3>
<pre><code class="language-python">import requests
import json
</code></pre>
<h3><strong>2. API Setup</strong></h3>
<pre><code class="language-python">url = &quot;Enter Your API address&quot;
keep_id = []
</code></pre>
<ul>
<li><code>url</code> stores the API address for sending requests. Replace it with your personal API.
(e.g. &quot;<a href="http://199.999.9.99:9900/hub/api/newobservation">http://199.999.9.99:9900/hub/api/newobservation</a>&quot;)</li>
<li><code>keep_id</code> ****is an empty list that will be used to store the id of the observation API response .</li>
</ul>
<h3><strong>3. Observation parameters</strong></h3>
<p><code>script</code> is a dictionary containing observation parameters. You can define the parameters, values, and formats in this part.</p>
<pre><code class="language-python">script= dict([(&quot;ObjectName&quot;, &quot;M32&quot;),                                                                                                 
                (&quot;StationName&quot;, &quot;SRO&quot;),                                                                                              
                (&quot;RA&quot;, &quot;05:35:17.29&quot;),                                                     
                (&quot;DEC&quot;, &quot;-05:23:27.9&quot;),                                                   
                (&quot;BinningXY&quot;, &quot;1,1&quot;),                                                                                                
                (&quot;CadenceInterval&quot;, &quot;00:00:00&quot;),                                                                                     
                (&quot;MaxAirmass&quot;, &quot;3&quot;),                                                                                                 
                (&quot;PA&quot;, &quot;0&quot;),                                                                                                         
                (&quot;Dither&quot;, &quot;0&quot;),                                                                                                     
                (&quot;ExpiryDate&quot;, &quot;2021-07-31 16:11:21&quot;),                                                                            
                (&quot;StartDate&quot;, &quot;2021-06-20 16:11:21&quot;),                                                                      
                (&quot;EndDate&quot;, &quot;2021-06-26 16:11:21&quot;),                                                                               
                (&quot;ExposuresMode&quot;, &quot;1&quot;),                                                                                              
                (&quot;M3Port&quot;, &quot;1&quot;),                                                                                                     
                (&quot;Filter&quot;, [&quot;B&quot;, &quot;V&quot;, &quot;R&quot;, &quot;I&quot;]),                                                                                    
                (&quot;Suffix&quot;, [&quot;{}_B&quot;.format(M32),&quot;{}_V&quot;.format(M32),&quot;{}_R&quot;.format(M32), &quot;{}_I&quot;.format(M32)]),      
                (&quot;Exposure&quot;, [&quot;120&quot;,&quot;120&quot;,&quot;120&quot;, &quot;120&quot;]),                                                                            
                (&quot;Repeat&quot;, [&quot;5&quot;,&quot;5&quot;,&quot;5&quot;, &quot;5&quot;])                                                                                       
              ])
</code></pre>

Parameter | Definition | Accepted Input Format
-- | -- | --
ObjectName | Target name for observation | object name
StationName | Specify TRT observatory | SRO, SBO, or GAO
RA | Right Ascension of the object | hh:mm:ss
DEC | Declination of the object | dd:mm:ss
BinningXY | Binning factor X,Y | pixels
  |   |  
CadenceInterval | Time between exposures | hh:mm:ss
MaxAirmass | Maximum airmass allowed for observations | number
PA | Position angle | degrees
Dither | Dithering offset | arcsec unit
(0: no dither, 1:3x3, 2:5x5) |   |  
ExpiryDate | Date and time the observation request expires | ISO format
StartDate | Start date and time of the observation | ISO format
EndDate | End date and time of the observation | ISO format
ExposuresMode | Mode of exposures | number
(1 : SEQUENCE, 2 : INTERLACED) |   |  
M3Port | Port number | number
Filter | List of filters | B, V, R, I
Suffix | Suffix add to image filenames for each filter | suffix
(e.g. {}_B, {}_V, {}_R, , {}_I) |   |  
Exposure | Exposure time for each filter | seconds
Repeat | Number of times to repeat each filter observation | number


<h3><strong>4. Sending the API request</strong></h3>
<pre><code class="language-python">payload = json.dumps({&quot;script&quot;: [ script] })
print(payload, &quot;\\n&quot;)
headers = {
              'Content-Type': 'application/json',
              'TRT': 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJfaWQiOiI1ZDk0MTdhNzQzNzUxYzBmNmNiZGRjMjAiLCJuYW1lIjoiS2FudGhhbmFrb3JuIE5veXNlbmEiLCJncm91cElkIjoxLCJncm91cE5hbWUiOiJyZXNlYXJjaGVyIiwicHJpb3JpdHlJZCI6IjY1OGFjYmJlMDhhYmY2MDI3ODNhMGFjOCIsInByaW9yaXR5Ijo5NSwic3RhcnREYXRlIjoiMjAyNC0wMS0wMVQwMDowMTowMC4wMDBaIiwiZXhwaXJlRGF0ZSI6IjIwMjQtMDQtMzBUMjM6NTk6MDAuMDAwWiIsImlhdCI6MTcwNDk1ODkwMiwiZXhwIjoxNzE0NDYyOTAyfQ.v9bQFhmrThw5sCpD1OAlpHWQa3v_v10EgeIuTxge2yE'
          }
response = requests.request(&quot;POST&quot;, url, headers=headers, data=payload)
keep_id.append(response.text)
print(response.text)
</code></pre>
<p>This section describes the process of sending the observation request to the target API:</p>
<ul>
<li>
<p>Preparing the Request Data</p>
<p>The code transforms your observation parameters stored in <code>script</code> into a JSON format, ensuring that the information is readable by the API.</p>
</li>
<li>
<p>Setting up the Communication Headers:</p>
<p>The headers specify the API request details, including JSON content type and your TRT authentication token.</p>
</li>
<li>
<p>Sending the Request:</p>
<p>The request, containing observation parameters and headers, is sent to the API endpoint (URL). The responses are stored in <code>keep_id</code> and printed.</p>
<pre><code class="language-json"># Example of the responses
{&quot;script&quot;: [{&quot;ObjectName&quot;: &quot;M32&quot;, &quot;StationName&quot;: &quot;SRO&quot;, &quot;RA&quot;: &quot;05:35:17.29&quot;, &quot;DEC&quot;: &quot;-05:23:27.9&quot;,
 &quot;Subframe&quot;: &quot;1&quot;, &quot;BinningXY&quot;: &quot;1,1&quot;, &quot;CadenceInterval&quot;: &quot;00:00:00&quot;, &quot;MaxAirmass&quot;: &quot;3&quot;, &quot;PA&quot;: &quot;0&quot;, 
 &quot;Dither&quot;: &quot;0&quot;, &quot;ExpiryDate&quot;: &quot;2024-02-20 16:11:21&quot;, &quot;StartDate&quot;: &quot;2024-02-16 16:11:21&quot;,
 &quot;EndDate&quot;: &quot;2024-02-17 16:11:21&quot;, &quot;ExposuresMode&quot;: &quot;1&quot;, &quot;M3Port&quot;: &quot;1&quot;, &quot;Filter&quot;: [&quot;B&quot;, &quot;V&quot;, &quot;R&quot;, &quot;I&quot;],
 &quot;Suffix&quot;: [&quot;M32_B&quot;, &quot;M32_V&quot;, &quot;M32_R&quot;, &quot;M32_I&quot;], &quot;Exposure&quot;: [&quot;120&quot;, &quot;120&quot;, &quot;120&quot;, &quot;120&quot;],
 &quot;Repeat&quot;: [&quot;5&quot;, &quot;5&quot;, &quot;5&quot;, &quot;5&quot;]}]}
</code></pre>
</li>
</ul>
<p><strong>Note:</strong></p>
<ul>
<li>Remember to replace <code>url</code> and <code>TRT</code> with your API address and authentication token.</li>
<li>You can adjust the observation parameters, values, and formats in the script.</li>
<li>View the results on your TRT observation page or through the provided link: <a href="https://trt.narit.or.th/observation">https://trt.narit.or.th/observation</a>.</li>
</ul>
<!-- notionvc: 3ac1f92d-6662-4159-8088-8f8fd6b378ff --><!--EndFragment-->
</body>
</html>