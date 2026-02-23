<html>
<body>
<!--StartFragment--><h1 data-start="108" data-end="131">Solar Panel Subsystem</h1>
<h2 data-start="133" data-end="157">I. Module Description</h2>
<p data-start="159" data-end="360">The energy generation subsystem is based on a monocrystalline photovoltaic module rated at 50 W. The module is identified as Model TS-M365-50 and is designed for low-voltage standalone DC applications.</p>
<p data-start="362" data-end="533">The panel serves as the primary renewable energy source for the system and operates in conjunction with an MPPT charge controller to maximize energy harvesting efficiency.</p>
<hr data-start="535" data-end="538">
<h2 data-start="540" data-end="573">II. Electrical Characteristics</h2>
<p data-start="575" data-end="691">The electrical parameters of the photovoltaic module under Standard Test Conditions (STC) are summarized in Table I.</p>
<h3 data-start="693" data-end="740">Table I — Electrical Performance Parameters</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Parameter | Symbol | Value
-- | -- | --
Maximum Power | PmaxP_{max}Pmax​ | 50 W
Power Tolerance | — | 0 to +5 W
Open Circuit Voltage | VocV_{oc}Voc​ | 24.62 V
Short Circuit Current | IscI_{sc}Isc​ | 2.51 A
Voltage at Maximum Power | VmpV_{mp}Vmp​ | 20.84 V
Current at Maximum Power | ImpI_{mp}Imp​ | 2.40 A

</div></div>
<p data-start="1091" data-end="1159">At the maximum power point (MPP), the module delivers approximately:</p>
<span class="katex-display"><span class="katex"><span class="katex-mathml"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><msub><mi>P</mi><mrow><mi>m</mi><mi>p</mi></mrow></msub><mo>=</mo><msub><mi>V</mi><mrow><mi>m</mi><mi>p</mi></mrow></msub><mo>×</mo><msub><mi>I</mi><mrow><mi>m</mi><mi>p</mi></mrow></msub><mo>=</mo><mn>20.84</mn><mo>×</mo><mn>2.40</mn><mo>≈</mo><mn>50</mn><mi>W</mi></mrow><annotation encoding="application/x-tex">P_{mp} = V_{mp} \times I_{mp} = 20.84 \times 2.40 \approx 50 W</annotation></semantics></math></span><span class="katex-html" aria-hidden="true"><span class="base"><span class="strut"></span><span class="mord"><span class="mord mathnormal">P</span><span class="msupsub"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="sizing reset-size6 size3 mtight"><span class="mord mtight"><span class="mord mathnormal mtight">m</span><span class="mord mathnormal mtight">p</span></span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist"><span></span></span></span></span></span></span><span class="mspace"></span><span class="mrel">=</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord"><span class="mord mathnormal">V</span><span class="msupsub"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="sizing reset-size6 size3 mtight"><span class="mord mtight"><span class="mord mathnormal mtight">m</span><span class="mord mathnormal mtight">p</span></span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist"><span></span></span></span></span></span></span><span class="mspace"></span><span class="mbin">×</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord"><span class="mord mathnormal">I</span><span class="msupsub"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="sizing reset-size6 size3 mtight"><span class="mord mtight"><span class="mord mathnormal mtight">m</span><span class="mord mathnormal mtight">p</span></span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist"><span></span></span></span></span></span></span><span class="mspace"></span><span class="mrel">=</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord">20.84</span><span class="mspace"></span><span class="mbin">×</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord">2.40</span><span class="mspace"></span><span class="mrel">≈</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord">50</span><span class="mord mathnormal">W</span></span></span></span></span>
<p data-start="1231" data-end="1364">The operating voltage at MPP (20.84 V) makes the panel suitable for charging 18–24 V class battery systems through an MPPT converter.</p>
<hr data-start="1366" data-end="1369">
<h2 data-start="1371" data-end="1421">III. Mechanical and Installation Specifications</h2>
<ul data-start="1423" data-end="1579">
<li data-start="1423" data-end="1456">
<p data-start="1425" data-end="1456">Dimensions: 425 × 675 × 20 mm</p>
</li>
<li data-start="1457" data-end="1485">
<p data-start="1459" data-end="1485">Series Fuse Rating: 12 A</p>
</li>
<li data-start="1486" data-end="1532">
<p data-start="1488" data-end="1532">Minimum Field Wiring: 14 AWG (Copper only)</p>
</li>
<li data-start="1533" data-end="1557">
<p data-start="1535" data-end="1557">Fire Rating: Class C</p>
</li>
<li data-start="1558" data-end="1579">
<p data-start="1560" data-end="1579">Certification: CE</p>
</li>
</ul>
<p data-start="1581" data-end="1722">The compact form factor allows mechanical integration directly on the mower chassis while maintaining acceptable weight and surface exposure.</p>
<hr data-start="1724" data-end="1727">
<h2 data-start="1729" data-end="1769">IV. System Integration Considerations</h2>
<p data-start="1771" data-end="1828">Several factors were considered in selecting this module:</p>
<ol data-start="1830" data-end="2447">
<li data-start="1830" data-end="1952">
<p data-start="1833" data-end="1952">Voltage Compatibility<br data-start="1854" data-end="1857">
The <span class="katex"><span class="katex-mathml"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>V</mi><mrow><mi>m</mi><mi>p</mi></mrow></msub></mrow><annotation encoding="application/x-tex">V_{mp}</annotation></semantics></math></span><span class="katex-html" aria-hidden="true"><span class="base"><span class="strut"></span><span class="mord"><span class="mord mathnormal">V</span><span class="msupsub"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="sizing reset-size6 size3 mtight"><span class="mord mtight"><span class="mord mathnormal mtight">m</span><span class="mord mathnormal mtight">p</span></span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist"><span></span></span></span></span></span></span></span></span></span> of 20.84 V is compatible with DC-DC conversion stages for battery charging.</p>
</li>
<li data-start="1954" data-end="2069">
<p data-start="1957" data-end="2069">Current Rating<br data-start="1971" data-end="1974">
The relatively low <span class="katex"><span class="katex-mathml"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>I</mi><mrow><mi>m</mi><mi>p</mi></mrow></msub></mrow><annotation encoding="application/x-tex">I_{mp}</annotation></semantics></math></span><span class="katex-html" aria-hidden="true"><span class="base"><span class="strut"></span><span class="mord"><span class="mord mathnormal">I</span><span class="msupsub"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="sizing reset-size6 size3 mtight"><span class="mord mtight"><span class="mord mathnormal mtight">m</span><span class="mord mathnormal mtight">p</span></span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist"><span></span></span></span></span></span></span></span></span></span> (2.40 A) simplifies conductor sizing and thermal management.</p>
</li>
<li data-start="2071" data-end="2223">
<p data-start="2074" data-end="2223">Power-to-Size Trade-off<br data-start="2097" data-end="2100">
A 50 W module provides sufficient charging capability for moderate-duty operation without excessive structural overhead.</p>
</li>
<li data-start="2225" data-end="2447">
<p data-start="2228" data-end="2447">MPPT Requirement<br data-start="2244" data-end="2247">
Due to irradiance variability, direct battery coupling would lead to suboptimal operation. Therefore, an MPPT-based charge controller is employed to maintain operation near the maximum power point.</p>
</li>
</ol>
<hr data-start="2449" data-end="2452">
<h2 data-start="2454" data-end="2490">V. Operational Role in the System</h2>
<p data-start="2492" data-end="2564">The photovoltaic module does not directly power the motors. Instead, it:</p>
<ul data-start="2566" data-end="2715">
<li data-start="2566" data-end="2603">
<p data-start="2568" data-end="2603">Charges the battery pack via MPPT</p>
</li>
<li data-start="2604" data-end="2635">
<p data-start="2606" data-end="2635">Extends operational runtime</p>
</li>
<li data-start="2636" data-end="2679">
<p data-start="2638" data-end="2679">Reduces dependency on external charging</p>
</li>
<li data-start="2680" data-end="2715">
<p data-start="2682" data-end="2715">Enables partial energy autonomy</p>
</li>
</ul>
<p data-start="2717" data-end="2848">The battery acts as an energy buffer to compensate for transient motor loads that exceed instantaneous solar generation capability.</p>
<!--EndFragment-->
</body>
</html>