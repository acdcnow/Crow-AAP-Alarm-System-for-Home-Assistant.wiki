<h1>Welcome to the Crow / AAP Alarm System Integration Wiki</h1>

<p>This is the official documentation for the <strong>Home Assistant Crow / AAP IP Module Integration</strong>.</p>

<p>This integration allows you to connect <strong>Crow Runner 8/16</strong>, <strong>Arrowhead Alarm Products (AAP)</strong>, and compatible alarm systems directly to Home Assistant using the <strong>IP Module (ESIM/TCP)</strong>.</p>

<hr>

<h2>🚀 Current Version (v1.2.8 and higher)</h2>
<p><em>Recommended for all new installations.</em></p>

<p>This version features a <strong>Monolithic Local Controller</strong> architecture. It does <strong>not</strong> require external Python libraries (removes dependency on <code>pycrowipmodule</code>) and features improved connection stability, keypad emulation, and local push updates.</p>

<h3>🔹 <a href="https://github.com/acdcnow/Crow-AAP-Alarm-System-for-Home-Assistant/wiki/Developer-Documentation:-Crow-AAP-IP-Module-Integration-Version-1.2.8-and-higher">Developer Documentation (v1.2.8+)</a></h3>
<p><strong>For Users & Integrators.</strong></p>
<ul>
  <li><strong>Installation & Setup:</strong> How to install the custom component.</li>
  <li><strong>Configuration Flow:</strong> Step-by-step guide to the UI wizard (Areas, Zones, Relays).</li>
  <li><strong>Entity Overview:</strong> Explanation of the Alarm Panel, Binary Sensors, and Switches.</li>
  <li><strong>Troubleshooting:</strong> Common issues and log interpretation.</li>
</ul>

<h3>🔹 <a href="https://github.com/acdcnow/Crow-AAP-Alarm-System-for-Home-Assistant/wiki/Technical-Design-Document:-Crow-AAP-IP-Module-Integration-for-Version-1.2.8-and-higher">Technical Design Document (v1.2.8+)</a></h3>
<p><strong>For Developers & Contributors.</strong></p>
<ul>
  <li><strong>Architecture:</strong> Deep dive into the <code>CrowIPAlarmPanel</code> class and TCP Direct Socket logic.</li>
  <li><strong>Protocol Specification:</strong> Detailed reference of the ASCII protocol handling (e.g., <code>ZO</code>, <code>ZC</code>, <code>AR</code>, <code>EX</code>).</li>
  <li><strong>State Management:</strong> How the internal state machine handles data flow.</li>
  <li><strong>Code Structure:</strong> File breakdown (<code>crow_service.py</code>, <code>__init__.py</code>, etc.).</li>
</ul>

<hr>

<h2>🏛️ Legacy Versions (Pre-1.2.8)</h2>
<p><em>For users running older releases relying on external dependencies.</em></p>

<p>These versions rely on the external <code>pycrowipmodule</code> library. Documentation is preserved here for historical reference and for users who have not yet upgraded.</p>

<h3>🔸 <a href="https://github.com/acdcnow/Crow-AAP-Alarm-System-for-Home-Assistant/wiki/Developer-&-Technical-Reference-Guide">Developer & Technical Reference Guide (Legacy)</a></h3>
<ul>
  <li>Original reference guide for older integration structures.</li>
</ul>

<h3>🔸 <a href="https://github.com/acdcnow/Crow-AAP-Alarm-System-for-Home-Assistant/wiki/Technical-Design-Document:-Crow-AAP-IP-Module-Integration">Technical Design Document (Legacy)</a></h3>
<ul>
  <li>Architecture and design notes for the dependency-based implementation.</li>
</ul>

<hr>

<h2>⚡ Quick Start (Current Version)</h2>
<ol>
  <li><strong>Install:</strong> Copy the <code>custom_components/crowipmodule</code> folder to your Home Assistant <code>config</code> directory (or use HACS).</li>
  <li><strong>Restart:</strong> Restart Home Assistant.</li>
  <li><strong>Add Integration:</strong> Go to <strong>Settings &gt; Devices & Services &gt; Add Integration</strong> and search for <strong>Crow IP Module</strong>.</li>
  <li><strong>Configure:</strong> Follow the wizard to define your Areas, Output Names, Zone Count, and Zone Types.</li>
  <li><strong>Connect:</strong> Enter the IP Address and Port (default <code>5002</code>) of your Alarm IP Module.</li>
</ol>

<hr>

<h3>📦 Supported Hardware</h3>
<ul>
  <li>Crow Runner 8</li>
  <li>Crow Runner 16</li>
  <li>Arrowhead Alarm Products (AAP) ESIM/IP Module</li>
</ul>

<p><em>Project maintained by <a href="https://github.com/acdcnow">acdcnow</a>.</em></p>