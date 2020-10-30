## This is an example recipe for the VC-files provided at thredds.





```python
import xarray as xr
import matplotlib.pyplot as plt
DS = xr.open_dataset("https://thredds.met.no/thredds/dodsC/meps25epsarchive/2020/09/29/meps_lagged_6_h_vc_2_5km_20200929T00Z.nc")

```


```python
DS
```




<div><svg style="position: absolute; width: 0; height: 0; overflow: hidden">
<defs>
<symbol id="icon-database" viewBox="0 0 32 32">
<title>Show/Hide data repr</title>
<path d="M16 0c-8.837 0-16 2.239-16 5v4c0 2.761 7.163 5 16 5s16-2.239 16-5v-4c0-2.761-7.163-5-16-5z"></path>
<path d="M16 17c-8.837 0-16-2.239-16-5v6c0 2.761 7.163 5 16 5s16-2.239 16-5v-6c0 2.761-7.163 5-16 5z"></path>
<path d="M16 26c-8.837 0-16-2.239-16-5v6c0 2.761 7.163 5 16 5s16-2.239 16-5v-6c0 2.761-7.163 5-16 5z"></path>
</symbol>
<symbol id="icon-file-text2" viewBox="0 0 32 32">
<title>Show/Hide attributes</title>
<path d="M28.681 7.159c-0.694-0.947-1.662-2.053-2.724-3.116s-2.169-2.030-3.116-2.724c-1.612-1.182-2.393-1.319-2.841-1.319h-15.5c-1.378 0-2.5 1.121-2.5 2.5v27c0 1.378 1.122 2.5 2.5 2.5h23c1.378 0 2.5-1.122 2.5-2.5v-19.5c0-0.448-0.137-1.23-1.319-2.841zM24.543 5.457c0.959 0.959 1.712 1.825 2.268 2.543h-4.811v-4.811c0.718 0.556 1.584 1.309 2.543 2.268zM28 29.5c0 0.271-0.229 0.5-0.5 0.5h-23c-0.271 0-0.5-0.229-0.5-0.5v-27c0-0.271 0.229-0.5 0.5-0.5 0 0 15.499-0 15.5 0v7c0 0.552 0.448 1 1 1h7v19.5z"></path>
<path d="M23 26h-14c-0.552 0-1-0.448-1-1s0.448-1 1-1h14c0.552 0 1 0.448 1 1s-0.448 1-1 1z"></path>
<path d="M23 22h-14c-0.552 0-1-0.448-1-1s0.448-1 1-1h14c0.552 0 1 0.448 1 1s-0.448 1-1 1z"></path>
<path d="M23 18h-14c-0.552 0-1-0.448-1-1s0.448-1 1-1h14c0.552 0 1 0.448 1 1s-0.448 1-1 1z"></path>
</symbol>
</defs>
</svg>
<style>/* CSS stylesheet for displaying xarray objects in jupyterlab.
 *
 */

:root {
  --xr-font-color0: var(--jp-content-font-color0, rgba(0, 0, 0, 1));
  --xr-font-color2: var(--jp-content-font-color2, rgba(0, 0, 0, 0.54));
  --xr-font-color3: var(--jp-content-font-color3, rgba(0, 0, 0, 0.38));
  --xr-border-color: var(--jp-border-color2, #e0e0e0);
  --xr-disabled-color: var(--jp-layout-color3, #bdbdbd);
  --xr-background-color: var(--jp-layout-color0, white);
  --xr-background-color-row-even: var(--jp-layout-color1, white);
  --xr-background-color-row-odd: var(--jp-layout-color2, #eeeeee);
}

.xr-wrap {
  min-width: 300px;
  max-width: 700px;
}

.xr-header {
  padding-top: 6px;
  padding-bottom: 6px;
  margin-bottom: 4px;
  border-bottom: solid 1px var(--xr-border-color);
}

.xr-header > div,
.xr-header > ul {
  display: inline;
  margin-top: 0;
  margin-bottom: 0;
}

.xr-obj-type,
.xr-array-name {
  margin-left: 2px;
  margin-right: 10px;
}

.xr-obj-type {
  color: var(--xr-font-color2);
}

.xr-sections {
  padding-left: 0 !important;
  display: grid;
  grid-template-columns: 150px auto auto 1fr 20px 20px;
}

.xr-section-item {
  display: contents;
}

.xr-section-item input {
  display: none;
}

.xr-section-item input + label {
  color: var(--xr-disabled-color);
}

.xr-section-item input:enabled + label {
  cursor: pointer;
  color: var(--xr-font-color2);
}

.xr-section-item input:enabled + label:hover {
  color: var(--xr-font-color0);
}

.xr-section-summary {
  grid-column: 1;
  color: var(--xr-font-color2);
  font-weight: 500;
}

.xr-section-summary > span {
  display: inline-block;
  padding-left: 0.5em;
}

.xr-section-summary-in:disabled + label {
  color: var(--xr-font-color2);
}

.xr-section-summary-in + label:before {
  display: inline-block;
  content: '►';
  font-size: 11px;
  width: 15px;
  text-align: center;
}

.xr-section-summary-in:disabled + label:before {
  color: var(--xr-disabled-color);
}

.xr-section-summary-in:checked + label:before {
  content: '▼';
}

.xr-section-summary-in:checked + label > span {
  display: none;
}

.xr-section-summary,
.xr-section-inline-details {
  padding-top: 4px;
  padding-bottom: 4px;
}

.xr-section-inline-details {
  grid-column: 2 / -1;
}

.xr-section-details {
  display: none;
  grid-column: 1 / -1;
  margin-bottom: 5px;
}

.xr-section-summary-in:checked ~ .xr-section-details {
  display: contents;
}

.xr-array-wrap {
  grid-column: 1 / -1;
  display: grid;
  grid-template-columns: 20px auto;
}

.xr-array-wrap > label {
  grid-column: 1;
  vertical-align: top;
}

.xr-preview {
  color: var(--xr-font-color3);
}

.xr-array-preview,
.xr-array-data {
  padding: 0 5px !important;
  grid-column: 2;
}

.xr-array-data,
.xr-array-in:checked ~ .xr-array-preview {
  display: none;
}

.xr-array-in:checked ~ .xr-array-data,
.xr-array-preview {
  display: inline-block;
}

.xr-dim-list {
  display: inline-block !important;
  list-style: none;
  padding: 0 !important;
  margin: 0;
}

.xr-dim-list li {
  display: inline-block;
  padding: 0;
  margin: 0;
}

.xr-dim-list:before {
  content: '(';
}

.xr-dim-list:after {
  content: ')';
}

.xr-dim-list li:not(:last-child):after {
  content: ',';
  padding-right: 5px;
}

.xr-has-index {
  font-weight: bold;
}

.xr-var-list,
.xr-var-item {
  display: contents;
}

.xr-var-item > div,
.xr-var-item label,
.xr-var-item > .xr-var-name span {
  background-color: var(--xr-background-color-row-even);
  margin-bottom: 0;
}

.xr-var-item > .xr-var-name:hover span {
  padding-right: 5px;
}

.xr-var-list > li:nth-child(odd) > div,
.xr-var-list > li:nth-child(odd) > label,
.xr-var-list > li:nth-child(odd) > .xr-var-name span {
  background-color: var(--xr-background-color-row-odd);
}

.xr-var-name {
  grid-column: 1;
}

.xr-var-dims {
  grid-column: 2;
}

.xr-var-dtype {
  grid-column: 3;
  text-align: right;
  color: var(--xr-font-color2);
}

.xr-var-preview {
  grid-column: 4;
}

.xr-var-name,
.xr-var-dims,
.xr-var-dtype,
.xr-preview,
.xr-attrs dt {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  padding-right: 10px;
}

.xr-var-name:hover,
.xr-var-dims:hover,
.xr-var-dtype:hover,
.xr-attrs dt:hover {
  overflow: visible;
  width: auto;
  z-index: 1;
}

.xr-var-attrs,
.xr-var-data {
  display: none;
  background-color: var(--xr-background-color) !important;
  padding-bottom: 5px !important;
}

.xr-var-attrs-in:checked ~ .xr-var-attrs,
.xr-var-data-in:checked ~ .xr-var-data {
  display: block;
}

.xr-var-data > table {
  float: right;
}

.xr-var-name span,
.xr-var-data,
.xr-attrs {
  padding-left: 25px !important;
}

.xr-attrs,
.xr-var-attrs,
.xr-var-data {
  grid-column: 1 / -1;
}

dl.xr-attrs {
  padding: 0;
  margin: 0;
  display: grid;
  grid-template-columns: 125px auto;
}

.xr-attrs dt, dd {
  padding: 0;
  margin: 0;
  float: left;
  padding-right: 10px;
  width: auto;
}

.xr-attrs dt {
  font-weight: normal;
  grid-column: 1;
}

.xr-attrs dt:hover span {
  display: inline-block;
  background: var(--xr-background-color);
  padding-right: 10px;
}

.xr-attrs dd {
  grid-column: 2;
  white-space: pre-wrap;
  word-break: break-all;
}

.xr-icon-database,
.xr-icon-file-text2 {
  display: inline-block;
  vertical-align: middle;
  width: 1em;
  height: 1.5em !important;
  stroke-width: 0;
  stroke: currentColor;
  fill: currentColor;
}
</style><div class='xr-wrap'><div class='xr-header'><div class='xr-obj-type'>xarray.Dataset</div></div><ul class='xr-sections'><li class='xr-section-item'><input id='section-bc2f158b-892b-4fe8-90ac-094ff1157436' class='xr-section-summary-in' type='checkbox' disabled ><label for='section-bc2f158b-892b-4fe8-90ac-094ff1157436' class='xr-section-summary'  title='Expand/collapse section'>Dimensions:</label><div class='xr-section-inline-details'><ul class='xr-dim-list'><li><span class='xr-has-index'>ensemble_member</span>: 30</li><li><span class='xr-has-index'>height0</span>: 1</li><li><span class='xr-has-index'>hybrid</span>: 65</li><li><span>nvcross</span>: 655</li><li><span class='xr-has-index'>time</span>: 62</li><li><span>two</span>: 2</li><li><span class='xr-has-index'>x</span>: 28384</li><li><span class='xr-has-index'>y</span>: 1</li></ul></div><div class='xr-section-details'></div></li><li class='xr-section-item'><input id='section-fbe60e80-25b5-4ba2-8346-4eff99f948c8' class='xr-section-summary-in' type='checkbox'  checked><label for='section-fbe60e80-25b5-4ba2-8346-4eff99f948c8' class='xr-section-summary' >Coordinates: <span>(8)</span></label><div class='xr-section-inline-details'></div><div class='xr-section-details'><ul class='xr-var-list'><li class='xr-var-item'><div class='xr-var-name'><span class='xr-has-index'>height0</span></div><div class='xr-var-dims'>(height0)</div><div class='xr-var-dtype'>float32</div><div class='xr-var-preview xr-preview'>0.0</div><input id='attrs-9f5c1687-0163-4933-87b1-a9304b1cf3f8' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-9f5c1687-0163-4933-87b1-a9304b1cf3f8' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-8f53befa-30d3-46ab-8b66-ea52ec5e7fbb' class='xr-var-data-in' type='checkbox'><label for='data-8f53befa-30d3-46ab-8b66-ea52ec5e7fbb' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>description :</span></dt><dd>height above ground</dd><dt><span>long_name :</span></dt><dd>height</dd><dt><span>positive :</span></dt><dd>up</dd><dt><span>units :</span></dt><dd>m</dd><dt><span>_ChunkSizes :</span></dt><dd>1</dd></dl></div><pre class='xr-var-data'>array([0.], dtype=float32)</pre></li><li class='xr-var-item'><div class='xr-var-name'><span class='xr-has-index'>hybrid</span></div><div class='xr-var-dims'>(hybrid)</div><div class='xr-var-dtype'>float64</div><div class='xr-var-preview xr-preview'>0.009869 0.02961 ... 0.9956 0.9985</div><input id='attrs-767370ce-2325-4e7e-a2a8-e9e471609f76' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-767370ce-2325-4e7e-a2a8-e9e471609f76' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-4d17157b-9fdd-4acb-a4e7-a4b499316d08' class='xr-var-data-in' type='checkbox'><label for='data-4d17157b-9fdd-4acb-a4e7-a4b499316d08' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>standard_name :</span></dt><dd>atmosphere_hybrid_sigma_pressure_coordinate</dd><dt><span>formula :</span></dt><dd>p(n,k,j,i) = ap(k) + b(k)*ps(n,j,i)</dd><dt><span>formula_terms :</span></dt><dd>ap: ap b: b ps: surface_air_pressure p0: p0</dd><dt><span>long_name :</span></dt><dd>atmosphere_hybrid_sigma_pressure_coordinate</dd><dt><span>positive :</span></dt><dd>down</dd><dt><span>_ChunkSizes :</span></dt><dd>65</dd></dl></div><pre class='xr-var-data'>array([0.009869, 0.029609, 0.049358, 0.069134, 0.088964, 0.108876, 0.128901,
       0.149073, 0.169427, 0.189999, 0.210865, 0.232107, 0.253729, 0.275688,
       0.297939, 0.320439, 0.343144, 0.366009, 0.388991, 0.412046, 0.43513 ,
       0.458198, 0.481207, 0.504113, 0.526872, 0.54944 , 0.571772, 0.593825,
       0.615555, 0.636918, 0.65787 , 0.678367, 0.698365, 0.717819, 0.736687,
       0.754923, 0.772484, 0.789327, 0.805406, 0.820678, 0.8351  , 0.848655,
       0.86138 , 0.873322, 0.884509, 0.894971, 0.904738, 0.91384 , 0.922307,
       0.930172, 0.937464, 0.944216, 0.950461, 0.95623 , 0.961557, 0.966477,
       0.971023, 0.975233, 0.979141, 0.982786, 0.986208, 0.989446, 0.992545,
       0.995552, 0.99852 ])</pre></li><li class='xr-var-item'><div class='xr-var-name'><span class='xr-has-index'>x</span></div><div class='xr-var-dims'>(x)</div><div class='xr-var-dtype'>float64</div><div class='xr-var-preview xr-preview'>0.0 1.0 2.0 ... 2.838e+04 2.838e+04</div><input id='attrs-ff73f191-8723-4f20-b341-8bc631439b60' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-ff73f191-8723-4f20-b341-8bc631439b60' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-aa3bf4fd-3074-4565-b226-ea4ab6f14ffc' class='xr-var-data-in' type='checkbox'><label for='data-aa3bf4fd-3074-4565-b226-ea4ab6f14ffc' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>axis :</span></dt><dd>x</dd><dt><span>long_name :</span></dt><dd>x-coordinate in Cartesian system</dd><dt><span>standard_name :</span></dt><dd>projection_x_coordinate</dd><dt><span>units :</span></dt><dd>1</dd><dt><span>_ChunkSizes :</span></dt><dd>28384</dd></dl></div><pre class='xr-var-data'>array([0.0000e+00, 1.0000e+00, 2.0000e+00, ..., 2.8381e+04, 2.8382e+04,
       2.8383e+04])</pre></li><li class='xr-var-item'><div class='xr-var-name'><span class='xr-has-index'>y</span></div><div class='xr-var-dims'>(y)</div><div class='xr-var-dtype'>float64</div><div class='xr-var-preview xr-preview'>0.0</div><input id='attrs-8f5d2d05-efba-4365-8bf1-76f3daaf41ed' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-8f5d2d05-efba-4365-8bf1-76f3daaf41ed' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-dc78d1dd-f3b9-4f0f-9bc0-c0d8e26cd458' class='xr-var-data-in' type='checkbox'><label for='data-dc78d1dd-f3b9-4f0f-9bc0-c0d8e26cd458' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>axis :</span></dt><dd>y</dd><dt><span>long_name :</span></dt><dd>y-coordinate in Cartesian system</dd><dt><span>standard_name :</span></dt><dd>projection_y_coordinate</dd><dt><span>units :</span></dt><dd>1</dd><dt><span>_ChunkSizes :</span></dt><dd>1</dd></dl></div><pre class='xr-var-data'>array([0.])</pre></li><li class='xr-var-item'><div class='xr-var-name'><span class='xr-has-index'>ensemble_member</span></div><div class='xr-var-dims'>(ensemble_member)</div><div class='xr-var-dtype'>int32</div><div class='xr-var-preview xr-preview'>0 1 2 3 4 5 6 ... 24 25 26 27 28 29</div><input id='attrs-2f059abe-df34-48d5-a551-0cd263e8990d' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-2f059abe-df34-48d5-a551-0cd263e8990d' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-2d853c90-ff14-45a5-8e44-e1bf2e9ff442' class='xr-var-data-in' type='checkbox'><label for='data-2d853c90-ff14-45a5-8e44-e1bf2e9ff442' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>standard_name :</span></dt><dd>realization</dd><dt><span>_ChunkSizes :</span></dt><dd>30</dd></dl></div><pre class='xr-var-data'>array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11, 12, 13, 14, 15, 16, 17,
       18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29], dtype=int32)</pre></li><li class='xr-var-item'><div class='xr-var-name'><span class='xr-has-index'>time</span></div><div class='xr-var-dims'>(time)</div><div class='xr-var-dtype'>datetime64[ns]</div><div class='xr-var-preview xr-preview'>2020-09-29 ... 2020-10-01T13:00:00</div><input id='attrs-5395aee8-35a3-4d4f-89b1-568dd0859edb' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-5395aee8-35a3-4d4f-89b1-568dd0859edb' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-21e00a23-1393-4c94-91bc-a7316fbae2c0' class='xr-var-data-in' type='checkbox'><label for='data-21e00a23-1393-4c94-91bc-a7316fbae2c0' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>long_name :</span></dt><dd>time</dd><dt><span>standard_name :</span></dt><dd>time</dd><dt><span>_ChunkSizes :</span></dt><dd>1</dd></dl></div><pre class='xr-var-data'>array([&#x27;2020-09-29T00:00:00.000000000&#x27;, &#x27;2020-09-29T01:00:00.000000000&#x27;,
       &#x27;2020-09-29T02:00:00.000000000&#x27;, &#x27;2020-09-29T03:00:00.000000000&#x27;,
       &#x27;2020-09-29T04:00:00.000000000&#x27;, &#x27;2020-09-29T05:00:00.000000000&#x27;,
       &#x27;2020-09-29T06:00:00.000000000&#x27;, &#x27;2020-09-29T07:00:00.000000000&#x27;,
       &#x27;2020-09-29T08:00:00.000000000&#x27;, &#x27;2020-09-29T09:00:00.000000000&#x27;,
       &#x27;2020-09-29T10:00:00.000000000&#x27;, &#x27;2020-09-29T11:00:00.000000000&#x27;,
       &#x27;2020-09-29T12:00:00.000000000&#x27;, &#x27;2020-09-29T13:00:00.000000000&#x27;,
       &#x27;2020-09-29T14:00:00.000000000&#x27;, &#x27;2020-09-29T15:00:00.000000000&#x27;,
       &#x27;2020-09-29T16:00:00.000000000&#x27;, &#x27;2020-09-29T17:00:00.000000000&#x27;,
       &#x27;2020-09-29T18:00:00.000000000&#x27;, &#x27;2020-09-29T19:00:00.000000000&#x27;,
       &#x27;2020-09-29T20:00:00.000000000&#x27;, &#x27;2020-09-29T21:00:00.000000000&#x27;,
       &#x27;2020-09-29T22:00:00.000000000&#x27;, &#x27;2020-09-29T23:00:00.000000000&#x27;,
       &#x27;2020-09-30T00:00:00.000000000&#x27;, &#x27;2020-09-30T01:00:00.000000000&#x27;,
       &#x27;2020-09-30T02:00:00.000000000&#x27;, &#x27;2020-09-30T03:00:00.000000000&#x27;,
       &#x27;2020-09-30T04:00:00.000000000&#x27;, &#x27;2020-09-30T05:00:00.000000000&#x27;,
       &#x27;2020-09-30T06:00:00.000000000&#x27;, &#x27;2020-09-30T07:00:00.000000000&#x27;,
       &#x27;2020-09-30T08:00:00.000000000&#x27;, &#x27;2020-09-30T09:00:00.000000000&#x27;,
       &#x27;2020-09-30T10:00:00.000000000&#x27;, &#x27;2020-09-30T11:00:00.000000000&#x27;,
       &#x27;2020-09-30T12:00:00.000000000&#x27;, &#x27;2020-09-30T13:00:00.000000000&#x27;,
       &#x27;2020-09-30T14:00:00.000000000&#x27;, &#x27;2020-09-30T15:00:00.000000000&#x27;,
       &#x27;2020-09-30T16:00:00.000000000&#x27;, &#x27;2020-09-30T17:00:00.000000000&#x27;,
       &#x27;2020-09-30T18:00:00.000000000&#x27;, &#x27;2020-09-30T19:00:00.000000000&#x27;,
       &#x27;2020-09-30T20:00:00.000000000&#x27;, &#x27;2020-09-30T21:00:00.000000000&#x27;,
       &#x27;2020-09-30T22:00:00.000000000&#x27;, &#x27;2020-09-30T23:00:00.000000000&#x27;,
       &#x27;2020-10-01T00:00:00.000000000&#x27;, &#x27;2020-10-01T01:00:00.000000000&#x27;,
       &#x27;2020-10-01T02:00:00.000000000&#x27;, &#x27;2020-10-01T03:00:00.000000000&#x27;,
       &#x27;2020-10-01T04:00:00.000000000&#x27;, &#x27;2020-10-01T05:00:00.000000000&#x27;,
       &#x27;2020-10-01T06:00:00.000000000&#x27;, &#x27;2020-10-01T07:00:00.000000000&#x27;,
       &#x27;2020-10-01T08:00:00.000000000&#x27;, &#x27;2020-10-01T09:00:00.000000000&#x27;,
       &#x27;2020-10-01T10:00:00.000000000&#x27;, &#x27;2020-10-01T11:00:00.000000000&#x27;,
       &#x27;2020-10-01T12:00:00.000000000&#x27;, &#x27;2020-10-01T13:00:00.000000000&#x27;],
      dtype=&#x27;datetime64[ns]&#x27;)</pre></li><li class='xr-var-item'><div class='xr-var-name'><span>latitude</span></div><div class='xr-var-dims'>(y, x)</div><div class='xr-var-dtype'>float32</div><div class='xr-var-preview xr-preview'>...</div><input id='attrs-ea1f4ce8-b186-47ef-90aa-486945303360' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-ea1f4ce8-b186-47ef-90aa-486945303360' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-61d54319-90a8-4994-a227-42f240277dbc' class='xr-var-data-in' type='checkbox'><label for='data-61d54319-90a8-4994-a227-42f240277dbc' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>standard_name :</span></dt><dd>latitude</dd><dt><span>long_name :</span></dt><dd>latitude</dd><dt><span>units :</span></dt><dd>degree_north</dd><dt><span>_ChunkSizes :</span></dt><dd>[    1 28384]</dd></dl></div><pre class='xr-var-data'>array([[58.416668, 58.418415, 58.42015 , ..., 58.951912, 60.803844, 60.629818]],
      dtype=float32)</pre></li><li class='xr-var-item'><div class='xr-var-name'><span>longitude</span></div><div class='xr-var-dims'>(y, x)</div><div class='xr-var-dtype'>float32</div><div class='xr-var-preview xr-preview'>...</div><input id='attrs-1cb308fb-4614-47c6-ac0e-db4118170e82' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-1cb308fb-4614-47c6-ac0e-db4118170e82' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-861896d5-121b-47a1-b7c7-c903cdd9f2ff' class='xr-var-data-in' type='checkbox'><label for='data-861896d5-121b-47a1-b7c7-c903cdd9f2ff' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>standard_name :</span></dt><dd>longitude</dd><dt><span>long_name :</span></dt><dd>longitude</dd><dt><span>units :</span></dt><dd>degree_east</dd><dt><span>_ChunkSizes :</span></dt><dd>[    1 28384]</dd></dl></div><pre class='xr-var-data'>array([[ 4.      ,  4.042931,  4.085867, ...,  5.731587, 10.679164,  8.566335]],
      dtype=float32)</pre></li></ul></div></li><li class='xr-section-item'><input id='section-e0397f2c-40e4-47f4-b3ec-08d7d7ca5bc4' class='xr-section-summary-in' type='checkbox'  ><label for='section-e0397f2c-40e4-47f4-b3ec-08d7d7ca5bc4' class='xr-section-summary' >Data variables: <span>(15)</span></label><div class='xr-section-inline-details'></div><div class='xr-section-details'><ul class='xr-var-list'><li class='xr-var-item'><div class='xr-var-name'><span>p0</span></div><div class='xr-var-dims'>()</div><div class='xr-var-dtype'>float64</div><div class='xr-var-preview xr-preview'>...</div><input id='attrs-4b8c1d4c-1f09-46c2-bb28-f2e62d5b69ec' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-4b8c1d4c-1f09-46c2-bb28-f2e62d5b69ec' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-fbe40b44-e5cf-4b2b-9c61-6e7218bd2dd8' class='xr-var-data-in' type='checkbox'><label for='data-fbe40b44-e5cf-4b2b-9c61-6e7218bd2dd8' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>units :</span></dt><dd>Pa</dd></dl></div><pre class='xr-var-data'>array(101325.)</pre></li><li class='xr-var-item'><div class='xr-var-name'><span>ap</span></div><div class='xr-var-dims'>(hybrid)</div><div class='xr-var-dtype'>float64</div><div class='xr-var-preview xr-preview'>...</div><input id='attrs-c02dcc30-4901-4751-89d0-d98847fb2fed' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-c02dcc30-4901-4751-89d0-d98847fb2fed' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-71b9d960-31bb-49c5-8cec-8c0908fa1479' class='xr-var-data-in' type='checkbox'><label for='data-71b9d960-31bb-49c5-8cec-8c0908fa1479' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>units :</span></dt><dd>Pa</dd><dt><span>_ChunkSizes :</span></dt><dd>65</dd></dl></div><pre class='xr-var-data'>array([1.000000e+03, 3.000106e+03, 5.001155e+03, 6.956677e+03, 8.772135e+03,
       1.040119e+04, 1.184597e+04, 1.310879e+04, 1.419206e+04, 1.509830e+04,
       1.583109e+04, 1.639341e+04, 1.678614e+04, 1.701125e+04, 1.707382e+04,
       1.698173e+04, 1.674539e+04, 1.637725e+04, 1.589142e+04, 1.530320e+04,
       1.462859e+04, 1.388383e+04, 1.308506e+04, 1.224789e+04, 1.138709e+04,
       1.051639e+04, 9.648243e+03, 8.793732e+03, 7.962462e+03, 7.162550e+03,
       6.400637e+03, 5.681940e+03, 5.010320e+03, 4.388388e+03, 3.817611e+03,
       3.298432e+03, 2.830398e+03, 2.412281e+03, 2.042206e+03, 1.717768e+03,
       1.436148e+03, 1.193762e+03, 9.861655e+02, 8.091107e+02, 6.589615e+02,
       5.323826e+02, 4.263381e+02, 3.380840e+02, 2.651563e+02, 2.053566e+02,
       1.567361e+02, 1.175779e+02, 8.637949e+01, 6.183519e+01, 4.281863e+01,
       2.836619e+01, 1.766124e+01, 1.001934e+01, 4.874737e+00, 1.768252e+00,
       3.367218e-01, 0.000000e+00, 0.000000e+00, 0.000000e+00, 0.000000e+00])</pre></li><li class='xr-var-item'><div class='xr-var-name'><span>b</span></div><div class='xr-var-dims'>(hybrid)</div><div class='xr-var-dtype'>float64</div><div class='xr-var-preview xr-preview'>...</div><input id='attrs-dccdb201-acc3-4c4e-94aa-f04325fd5f2f' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-dccdb201-acc3-4c4e-94aa-f04325fd5f2f' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-5b72f798-e091-4e6e-9eef-d6da6748e97b' class='xr-var-data-in' type='checkbox'><label for='data-5b72f798-e091-4e6e-9eef-d6da6748e97b' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>units :</span></dt><dd>1</dd><dt><span>_ChunkSizes :</span></dt><dd>65</dd></dl></div><pre class='xr-var-data'>array([0.000000e+00, 0.000000e+00, 0.000000e+00, 4.773400e-04, 2.390190e-03,
       6.224485e-03, 1.199055e-02, 1.969914e-02, 2.936180e-02, 4.099077e-02,
       5.462470e-02, 7.031645e-02, 8.806256e-02, 1.077996e-01, 1.294334e-01,
       1.528422e-01, 1.778795e-01, 2.043782e-01, 2.321551e-01, 2.610152e-01,
       2.907568e-01, 3.211753e-01, 3.520678e-01, 3.832360e-01, 4.144902e-01,
       4.456509e-01, 4.765512e-01, 5.070378e-01, 5.369720e-01, 5.662294e-01,
       5.947008e-01, 6.222905e-01, 6.489165e-01, 6.745090e-01, 6.990097e-01,
       7.223700e-01, 7.445505e-01, 7.655194e-01, 7.852511e-01, 8.037254e-01,
       8.209262e-01, 8.368732e-01, 8.516475e-01, 8.653365e-01, 8.780054e-01,
       8.897166e-01, 9.005300e-01, 9.105030e-01, 9.196905e-01, 9.281450e-01,
       9.359172e-01, 9.430559e-01, 9.496080e-01, 9.556194e-01, 9.611345e-01,
       9.661967e-01, 9.708490e-01, 9.751337e-01, 9.790929e-01, 9.827688e-01,
       9.862043e-01, 9.894460e-01, 9.925449e-01, 9.955522e-01, 9.985196e-01])</pre></li><li class='xr-var-item'><div class='xr-var-name'><span>vcross_name</span></div><div class='xr-var-dims'>(nvcross)</div><div class='xr-var-dtype'>|S64</div><div class='xr-var-preview xr-preview'>...</div><input id='attrs-ea5d5892-5fba-4543-aa49-c3d474a100c3' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-ea5d5892-5fba-4543-aa49-c3d474a100c3' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-5b69cf46-cc63-499b-9964-f6fcb4e32ead' class='xr-var-data-in' type='checkbox'><label for='data-5b69cf46-cc63-499b-9964-f6fcb4e32ead' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>bounds :</span></dt><dd>vcross_bnds</dd><dt><span>_ChunkSizes :</span></dt><dd>[655  80]</dd></dl></div><pre class='xr-var-data'>array([b&#x27;(58N;4E)-(58N;14E)&#x27;, b&#x27;(60N;4E)-(60N;14E)&#x27;, b&#x27;(62N;4E)-(62N;20E)&#x27;,
       ..., b&#x27;STAVANGER SENTRALSYKEHUS - ENSX&#x27;, b&#x27;GJOVIK - ENZZ&#x27;,
       b&#x27;AAL - \xc5L I HALLINGDAL&#x27;], dtype=&#x27;|S64&#x27;)</pre></li><li class='xr-var-item'><div class='xr-var-name'><span>vcross_bnds</span></div><div class='xr-var-dims'>(nvcross, two)</div><div class='xr-var-dtype'>int32</div><div class='xr-var-preview xr-preview'>...</div><input id='attrs-061cc4f0-960f-4676-8257-efbc8f0a0d47' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-061cc4f0-960f-4676-8257-efbc8f0a0d47' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-3ebb37f0-b447-448d-bcbd-bf90e535c5f2' class='xr-var-data-in' type='checkbox'><label for='data-3ebb37f0-b447-448d-bcbd-bf90e535c5f2' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>description :</span></dt><dd>start- and end-position (included) in lat- and lon-dimensions for each vert. cross-section</dd><dt><span>_ChunkSizes :</span></dt><dd>[655   2]</dd></dl></div><pre class='xr-var-data'>array([[    0,   232],
       [  233,   454],
       [  455,   787],
       ...,
       [28381, 28381],
       [28382, 28382],
       [28383, 28383]], dtype=int32)</pre></li><li class='xr-var-item'><div class='xr-var-name'><span>specific_humidity_ml</span></div><div class='xr-var-dims'>(time, ensemble_member, hybrid, y, x)</div><div class='xr-var-dtype'>float32</div><div class='xr-var-preview xr-preview'>...</div><input id='attrs-ffebaf01-fb0b-4ccc-a3f1-3d821b91a691' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-ffebaf01-fb0b-4ccc-a3f1-3d821b91a691' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-0d9b5d84-d98b-44f9-8873-e15f2ec15138' class='xr-var-data-in' type='checkbox'><label for='data-0d9b5d84-d98b-44f9-8873-e15f2ec15138' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>long_name :</span></dt><dd>Specific humidity model levels</dd><dt><span>standard_name :</span></dt><dd>specific_humidity</dd><dt><span>units :</span></dt><dd>kg/kg</dd><dt><span>_ChunkSizes :</span></dt><dd>[    1     1    65     1 28384]</dd></dl></div><pre class='xr-var-data'>[3431625600 values with dtype=float32]</pre></li><li class='xr-var-item'><div class='xr-var-name'><span>turbulent_kinetic_energy_ml</span></div><div class='xr-var-dims'>(time, ensemble_member, hybrid, y, x)</div><div class='xr-var-dtype'>float32</div><div class='xr-var-preview xr-preview'>...</div><input id='attrs-1ac643c9-5d8e-4634-aac0-7f818a553fe3' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-1ac643c9-5d8e-4634-aac0-7f818a553fe3' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-e634c8f1-829f-4c73-8ac5-e760c58db1c3' class='xr-var-data-in' type='checkbox'><label for='data-e634c8f1-829f-4c73-8ac5-e760c58db1c3' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>long_name :</span></dt><dd>Turbulent kinetic energy (TKE)</dd><dt><span>metno_name :</span></dt><dd>turbulent_kinetic_energy</dd><dt><span>units :</span></dt><dd>m^2/s^2</dd><dt><span>_ChunkSizes :</span></dt><dd>[    1     1    65     1 28384]</dd></dl></div><pre class='xr-var-data'>[3431625600 values with dtype=float32]</pre></li><li class='xr-var-item'><div class='xr-var-name'><span>cloud_area_fraction_ml</span></div><div class='xr-var-dims'>(time, ensemble_member, hybrid, y, x)</div><div class='xr-var-dtype'>float32</div><div class='xr-var-preview xr-preview'>...</div><input id='attrs-83e7116d-4032-4bc6-9dc0-d414fa690daa' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-83e7116d-4032-4bc6-9dc0-d414fa690daa' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-43bc9c20-c8cb-46f9-80f1-58a19960cd0a' class='xr-var-data-in' type='checkbox'><label for='data-43bc9c20-c8cb-46f9-80f1-58a19960cd0a' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>long_name :</span></dt><dd>Cloud cover in model levels</dd><dt><span>standard_name :</span></dt><dd>cloud_area_fraction</dd><dt><span>units :</span></dt><dd>%</dd><dt><span>_ChunkSizes :</span></dt><dd>[    1     1    65     1 28384]</dd></dl></div><pre class='xr-var-data'>[3431625600 values with dtype=float32]</pre></li><li class='xr-var-item'><div class='xr-var-name'><span>air_temperature_ml</span></div><div class='xr-var-dims'>(time, ensemble_member, hybrid, y, x)</div><div class='xr-var-dtype'>float32</div><div class='xr-var-preview xr-preview'>...</div><input id='attrs-7e5cd8b3-130f-4276-8801-d3a657b6ddfe' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-7e5cd8b3-130f-4276-8801-d3a657b6ddfe' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-08097f11-d659-4f99-9a85-089c7e50fd31' class='xr-var-data-in' type='checkbox'><label for='data-08097f11-d659-4f99-9a85-089c7e50fd31' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>long_name :</span></dt><dd>Air temperature model levels</dd><dt><span>standard_name :</span></dt><dd>air_temperature</dd><dt><span>units :</span></dt><dd>K</dd><dt><span>_ChunkSizes :</span></dt><dd>[    1     1    65     1 28384]</dd></dl></div><pre class='xr-var-data'>[3431625600 values with dtype=float32]</pre></li><li class='xr-var-item'><div class='xr-var-name'><span>x_wind_ml</span></div><div class='xr-var-dims'>(time, ensemble_member, hybrid, y, x)</div><div class='xr-var-dtype'>float32</div><div class='xr-var-preview xr-preview'>...</div><input id='attrs-fc2e7248-28e3-4e0e-a7cd-e822f99bdf09' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-fc2e7248-28e3-4e0e-a7cd-e822f99bdf09' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-f797f8b7-43ae-4928-88a1-838768d8bb42' class='xr-var-data-in' type='checkbox'><label for='data-f797f8b7-43ae-4928-88a1-838768d8bb42' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>long_name :</span></dt><dd>Zonal wind model levels</dd><dt><span>standard_name :</span></dt><dd>x_wind</dd><dt><span>units :</span></dt><dd>m/s</dd><dt><span>_ChunkSizes :</span></dt><dd>[    1     1    65     1 28384]</dd></dl></div><pre class='xr-var-data'>[3431625600 values with dtype=float32]</pre></li><li class='xr-var-item'><div class='xr-var-name'><span>y_wind_ml</span></div><div class='xr-var-dims'>(time, ensemble_member, hybrid, y, x)</div><div class='xr-var-dtype'>float32</div><div class='xr-var-preview xr-preview'>...</div><input id='attrs-19c0b055-f14a-45a7-aa7d-4a50d1d32094' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-19c0b055-f14a-45a7-aa7d-4a50d1d32094' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-f30798ce-f590-4636-a76e-65fcd5a666d0' class='xr-var-data-in' type='checkbox'><label for='data-f30798ce-f590-4636-a76e-65fcd5a666d0' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>long_name :</span></dt><dd>Meridional wind model levels</dd><dt><span>standard_name :</span></dt><dd>y_wind</dd><dt><span>units :</span></dt><dd>m/s</dd><dt><span>_ChunkSizes :</span></dt><dd>[    1     1    65     1 28384]</dd></dl></div><pre class='xr-var-data'>[3431625600 values with dtype=float32]</pre></li><li class='xr-var-item'><div class='xr-var-name'><span>surface_air_pressure</span></div><div class='xr-var-dims'>(time, ensemble_member, height0, y, x)</div><div class='xr-var-dtype'>float32</div><div class='xr-var-preview xr-preview'>...</div><input id='attrs-a6743b27-6943-4151-b4f8-1df400b16f99' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-a6743b27-6943-4151-b4f8-1df400b16f99' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-f5c1af45-b628-4499-8d21-c41a086ca858' class='xr-var-data-in' type='checkbox'><label for='data-f5c1af45-b628-4499-8d21-c41a086ca858' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>long_name :</span></dt><dd>Surface air pressure</dd><dt><span>standard_name :</span></dt><dd>surface_air_pressure</dd><dt><span>units :</span></dt><dd>Pa</dd><dt><span>_ChunkSizes :</span></dt><dd>[    1    30     1     1 28384]</dd></dl></div><pre class='xr-var-data'>[52794240 values with dtype=float32]</pre></li><li class='xr-var-item'><div class='xr-var-name'><span>surface_geopotential</span></div><div class='xr-var-dims'>(time, ensemble_member, height0, y, x)</div><div class='xr-var-dtype'>float32</div><div class='xr-var-preview xr-preview'>...</div><input id='attrs-2523e4b7-0513-40e8-a006-ca1a92235a15' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-2523e4b7-0513-40e8-a006-ca1a92235a15' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-3a022977-a6a8-4495-971e-905fe062e903' class='xr-var-data-in' type='checkbox'><label for='data-3a022977-a6a8-4495-971e-905fe062e903' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>long_name :</span></dt><dd>Surface geopotential (fis)</dd><dt><span>standard_name :</span></dt><dd>surface_geopotential</dd><dt><span>units :</span></dt><dd>m^2/s^2</dd><dt><span>_ChunkSizes :</span></dt><dd>[    1    30     1     1 28384]</dd></dl></div><pre class='xr-var-data'>[52794240 values with dtype=float32]</pre></li><li class='xr-var-item'><div class='xr-var-name'><span>upward_air_velocity_ml</span></div><div class='xr-var-dims'>(time, ensemble_member, hybrid, y, x)</div><div class='xr-var-dtype'>float32</div><div class='xr-var-preview xr-preview'>...</div><input id='attrs-2c14e637-975b-42c8-8819-1d80728107db' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-2c14e637-975b-42c8-8819-1d80728107db' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-cf10acde-3174-4e5f-9d8f-029f35176330' class='xr-var-data-in' type='checkbox'><label for='data-cf10acde-3174-4e5f-9d8f-029f35176330' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>long_name :</span></dt><dd>Vertical vind model levels</dd><dt><span>standard_name :</span></dt><dd>upward_air_velocity</dd><dt><span>units :</span></dt><dd>m/s</dd><dt><span>_ChunkSizes :</span></dt><dd>[    1     1    65     1 28384]</dd></dl></div><pre class='xr-var-data'>[3431625600 values with dtype=float32]</pre></li><li class='xr-var-item'><div class='xr-var-name'><span>icing_index_ml</span></div><div class='xr-var-dims'>(time, ensemble_member, hybrid, y, x)</div><div class='xr-var-dtype'>float32</div><div class='xr-var-preview xr-preview'>...</div><input id='attrs-d2aaee9d-6daf-4adf-93a2-019fc3cf4388' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-d2aaee9d-6daf-4adf-93a2-019fc3cf4388' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-82108904-3a9b-47aa-a9d8-b23e808a1103' class='xr-var-data-in' type='checkbox'><label for='data-82108904-3a9b-47aa-a9d8-b23e808a1103' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>long_name :</span></dt><dd>Icing index in model levels</dd><dt><span>metno_name :</span></dt><dd>icing_index_ml</dd><dt><span>units :</span></dt><dd>1</dd><dt><span>_ChunkSizes :</span></dt><dd>[    1     1    65     1 28384]</dd></dl></div><pre class='xr-var-data'>[3431625600 values with dtype=float32]</pre></li></ul></div></li><li class='xr-section-item'><input id='section-96963685-d090-4a94-b318-c3965499d6ac' class='xr-section-summary-in' type='checkbox'  ><label for='section-96963685-d090-4a94-b318-c3965499d6ac' class='xr-section-summary' >Attributes: <span>(17)</span></label><div class='xr-section-inline-details'></div><div class='xr-section-details'><dl class='xr-attrs'><dt><span>Conventions :</span></dt><dd>CF-1.6</dd><dt><span>institution :</span></dt><dd>Norwegian Meteorological Institute, MET Norway</dd><dt><span>creator_url :</span></dt><dd>met.no</dd><dt><span>source :</span></dt><dd>MEPS 2.5km</dd><dt><span>min_time :</span></dt><dd>2020-10-01 12:00:00Z</dd><dt><span>max_time :</span></dt><dd>2020-10-01</dd><dt><span>geospatial_lat_min :</span></dt><dd>49.8</dd><dt><span>geospatial_lat_max :</span></dt><dd>75.2</dd><dt><span>geospatial_lon_min :</span></dt><dd>18.1</dd><dt><span>geospatial_lon_max :</span></dt><dd>54.2</dd><dt><span>references :</span></dt><dd>unknown</dd><dt><span>license :</span></dt><dd>https://www.met.no/en/free-meteorological-data/Licensing-and-crediting</dd><dt><span>comment :</span></dt><dd>none</dd><dt><span>history :</span></dt><dd>2020-09-28T21:23:03 creation by fimex</dd><dt><span>DODS.strlen :</span></dt><dd>80</dd><dt><span>DODS.dimName :</span></dt><dd>nvcross_strlen</dd><dt><span>DODS_EXTRA.Unlimited_Dimension :</span></dt><dd>time</dd></dl></div></li></ul></div></div>




```python
# Decode from Latin1 due to æ,ø,å chars and print all vcross
for name in DS.vcross_name.str.decode("latin1"):
    print(name.values)
```

    (58N;4E)-(58N;14E)
    (60N;4E)-(60N;14E)
    (62N;4E)-(62N;20E)
    (64N;4E)-(64N;20E)
    (65N;4E)-(65N;20E)
    (66N;4E)-(66N;22E)
    (67N;4E)-(67N;22E)
    Shetland -Flesland
    Shetland -Sola
    Shetland SW-NE
    Jan Mayen - Brønnøysund
    Jan Mayen - Tromsø
    Jan Mayen SW-NE
    (6730N;4E)-(6730N;24E)
    (6825N;4E)-(6825N;32E)
    (69N;0E)-(69N;32E)
    (6930N;0E)-(6930N;32E)
    (70N;0E)-(70N;32E)
    W-E Finnmark
    (71N;14E)-(71N;32E)
    (72N;6E)-(55N;6E)
    (72N;8E)-(55N;8E)
    (81N;10E)-S
    (81N;12E)-S
    (81N;14E)-S
    (81N;16E)-S
    (81N;18E)-S
    (81N;20E)-S
    (81N;22E)-S
    (81N;24E)-S
    (81N;26E)-S
    (81N;28E)-S
    (81N;30E)-S
    (59N;004E)-(59N;014E)
    (61N;000E)-(61N;020E)
    (63N;000E)-(63N;020E)
    (66N;000E)-(6130N;018E)
    (64.35N;0E)-(59N;20E)
    SW-NE Øst-Finnmark
    SW-NE Nordland-Troms
    Varangerhalvøya
    Nordkinnhalvøya
    SE ENBO
    SE ENAN
    (66N;009E)-(73N;032E)
    (67N;009E)-(7330N;02725E)
    (6730N;000E)-(63N;020E)
    NW-SE (6900N;000E)-(65N;020E)
    NW-SE Sør-Helgeland
    NW-SE (70N;008E)-(6630N;024E)
    NW-SE (7100N;012E)-(6730N;026E)
    NW-SE (7200N;020E)-(69N;028E)
    NW-SE ENHV
    NW-SE ENNK
    Svenskegrensa-Kvaløya
    NW-SE (7300N;024E)-(6930N;032E)
    NW-SE (72N; 016E)-(68N;022E)
    NW-SE (70N; 010W)-(66N;018E)
    NW-SE sør-norge 9
    NW-SE sør-norge 8
    NW-SE sør-norge 7
    NW-SE sør-norge 6
    NW-SE sør-norge 5
    NW-SE sør-norge 4
    NW-SE sør-norge 3
    NW-SE sør-norge 2
    SW-NE sør-norge 1
    SW-NE sør-norge 2
    SW-NE sør-norge 3
    SW-NE sør-norge 4
    SW-NE sør-norge 5
    Rognsundet
    Fugløysundet
    Ekofisk - Sola
    Sleipner - Sola
    Heimdal - Sola
    Heimdal - Flesland
    Oseberg - Flesland
    Gullfaks - Flesland
    Gullfaks - Florø
    Heidrun - Kvernberget
    Norne - Brønnøysund
    Jotunheimen 1
    Jotunheimen  2
    Telemark
    Folgefonn
    Nesbyen 1
    Nesbyen 2
    Nesbyen 3
    Nesbyen 4
    Nesbyen 5
    Nesbyen 6
    Nesbyen 7
    Nesbyen 8
    AAL-ENRT
    ENAN-ENAT
    ENAT-ENSS
    ENBG-ENFL
    ENBO-ENEV
    ENBO-ENVR
    ENEV-ENTC
    ENFL-ENKB
    ENKB-ENRT
    ENKH-ENSX
    ENLX-ENBG
    ENLX-ENFL
    ENLX-ENKH
    ENLX-ENRT
    ENLX-ENSX
    ENLX-XZFR
    ENLX-ENTS
    ENMS-ENRA
    ENNM-ENST
    ENRA-ENBO
    ENRT-ENNM
    ENST-ENBO
    ENSX-ENBG
    ENTC-ENMH
    ENVR-ENAN
    ENVR-ENEV
    ENZZ-ENKB
    ENTS-ENRT
    ENJS-ENZV
    JAN MAYEN - 01001/ENJA
    ANDENES - 01010/ENAN
    ØRLAND - 01241/ENOL
    SOLA/STAVANGER - 01415/ENZV
    EKOFISK - 01400/ENEK
    KALLAX/LULEÅ - 02185/ESPA
    SUNDSVALL/TIMRA - 02365/ESNN
    LANDVETTER/GØTEBORG - 02527/ESGG
    VISBY - 02591/ESSV
    SODANKYLA - 02836
    JOKIOINEN - 02963
    LERWICK - 03005
    KASTRUP/KØBENHAVN - 06180/EKCH
    SCHLESWIG - 10035
    MURMANSK - 22113/ULMM
    ALTA - ENAT
    BANAK/LAKSELV - ENNA
    HAMMERFEST - ENHF
    BERLEVÅG - ENBV
    MEHAMN - ENMH
    BÅTSFJORD - ENBS
    HONNINGSVÅG - ENHV
    VADSØ - ENVD
    SVARTNES/VARDØ - ENSS
    HØYBUKTMOEN/KIRKENES - ENKR
    LANGNES/TROMSØ - ENTC
    HASVIK - ENHK
    BARDUFOSS - ENDU
    BODØ - ENBO
    RØSSVOLL/MO I RANA - ENRA
    SVOLVÆR - ENSH
    LEKNES - ENLK
    RØST - ENRS
    SKAGEN/STOKMARKNES - ENSK
    SØRKJOSEN - ENSR
    VÆRØY - ENVR
    EVENES/HARSTAD/NARVIK - ENEV
    FRAMNES/NARVIK - ENNK
    STOKKA/SANDNESSJØEN - ENST
    KJÆRSTAD/MOSJØEN - ENMS
    BRØNNØYSUND - ENBN
    VÆRNES/TRONDHEIM - ENVA
    RØROS - ENRO
    NAMSOS - ENNM
    RYUM/RØRVIK - ENRM
    VIGRA/ÅLESUND - ENAL
    MOLDE - ENML
    KVERNBERGET/KRISTIANSUND - ENKB
    FØRDE - ENFD
    BRINGELAND/FØRDE - ENBL
    FLORØ - ENFL
    HOVDEN/ØRSTA-VOLDA - ENOV
    SOGNDAL - ENSG
    SANDANE - ENSD
    FLESLAND/BERGEN - ENBR
    BØMOEN/VOSS - ENBM
    SØRSTOKKEN/STORD - ENSO
    HAUGESUND - ENHD
    LISTA/FARSUND - ENLI
    GARDERMOEN - ENGM
    RYGGE/MOSS - ENRY
    TORP/SANDEFJORD - ENTO
    KJEVIK/KRISTIANSAND - ENCN
    NOTODDEN - ENNO
    DAGALI/GEILO - ENDI
    LEIRIN/FAGERNES - ENFG
    GEITERYGGEN/SKIEN - ENSN
    STARMOEN/ELVERUM - ENHN
    HAMAR - ENHA
    KJELLER/LILLESTRØM - ENKJ
    RAKKESTAD - ENRK
    KLANTEN/GOL - ENKL
    GULLFAKS C - ENGC
    HEIDRUN A - ENHE
    STATFJORD A - ENSF
    STATFJORD B - ENFB
    ULA - ENLA
    TROLL A - ENQA
    TROLL C - ENQC
    SNORRE A - ENSE
    SNORRE B - ENQR
    VALHALL A - ENVH
    SLEIPNER A - ENSL
    FRIGG - ENFR
    OSEBERG - ENQE
    HEIMDAL ENHM
    NORNE A - ENNE
    DRAUGEN - ENDR
    GOLDENEYE
    STOCKHOLM/BROMMA - ESSB
    Trollhattan - ESGT
    KARLSBORG - ESIA
    KARLSTAD - ESOK
    BORLANGE - ESSD
    ØSTERSUND - ESNZ
    Umeå - ESNU
    ÅLBORG - EKYT
    KARUP - EKKA
    Ivalo - EFIV
    ROVANIEMI - EFRO
    JYVASKYLA - EFJY
    KARASJOK
    KAUTOKEINO
    TORSVÅG FYR
    SLETTNES FYR
    FROHAVET
    SVINØY/STAD
    FANARÅKEN
    SAUDA
    ODDA
    DYRANUT TURISTHYTTE
    LUSTER
    STRYN
    ÅNDALSNES
    OPPDAL
    BUHOLMRÅSA
    OBRESTAD FYR
    SANDHAUG TURISTHYTTE
    SANDHAUG/VALLE
    FINSE
    BLÅSJØ
    TJØRHOM/SIRDAL
    TONSTAD
    HEREFOSS
    HOVDEN
    VALLE; KVITESEID
    EVJE; SETESDAL
    LYNGØR FYR
    MANDAL
    TREUNGEN
    VRÅDAL
    GAUSTATOPPEN
    KOPPANG
    KIRKENÆR
    HURDAL VERK
    SKOTTERUD
    LILLEHAMMER
    VÅGÅ
    BJORLI/LESJA
    ALVDAL
    GULSVIK/FLÅ
    THOMLEVOLD/DOKKA
    RANDSFJORDEN
    HAGAHOGGET
    DRAMMEN
    OSLO-BLINDERN
    SEVEROMORSK
    OLENEGORSK
    MONCHEGORSK
    ALAKURTII
    Arstad
    Polarsirkelsenteret
    Glomfjord
    FILEFJELL (N6212 E00800)
    LYSEBOTN  (N5900 E00635)
    STØLSHEIMEN (N6050 E00520)
    KVAM (N6023 E00600)
    JOTUNHEIMEN (N6130 E00755)
    BERKÅK (N6250 E01000)
    HÆGEBOSTAD N5820; E00712
    IVELAND  N5827; E00755
    ENGK Arendal LH Gullknapp N5831 E00842
    HVITTINGFOSS N5927; E00959
    SMØGEN N5835; E01104
    RAULAND N5944; E00800
    Odense/Beldringe  N5528 E01019
    Roskilde N5535 E01208
    Aholt N5643 E01130
    GREIFSWALD
    LEBA
    TALLIN
    LIEPAJA
    RIGA
    KANDALAKSA
    KEM
    Oulu
    Vesterås
    Arvika
    Kattegat
    Kiruna
    Sorsele
    Vilnius
    Måseskjar
    SVEG
    BIRCH4A
    BIRCH4B
    BIRCH4C
    BIRCH6A
    BIRCH 3A
    BIRCH 5A
    BIRCH 5C
    BIRCH 4C/D
    BIRCH 6C
    VIDSEL
    TJORVI
    Siauliai AB
    N-6
    N-10
    N-9
    TEAK 2b
    N-11
    N-14 FEMUNDEN
    RENA
    Rute 1
    Rute 2
    Kilpisjarvi
    TEAK1aN
    TEAK1bE
    BYGDIN
    TEAK1dS
    TEAK2a
    TEAK2c
    TEAK3a
    OAK1b
    OAK1a
    TEAK4
    OAK2b
    OAK2a
    HALKAVARRE
    PALANGA
    PAJUOSTIS
    KAUNAS
    TARTU
    KLAIPEDA
    KALINGRAD
    SAAREMAA
    MINSK
    LIDA
    SUWALKI
    ESPO2
    Shearwater
    Clipper PT
    L9
    LEEUWARDEN
    Fisker-yttergrense FIR
    Fladen-yttergrense FIR
    Viking søraust
    Utsira_N-Viking
    Viking-V yttergrense FIR
    Storegga-V
    Utenfor Frøyabanken
    BRENT A
    GRO/DALSNUTEN
    midtpunkt Ekofisk-Sola
    midtpunkt Sleipner-Sola
    midtpunkt Heimdal-Sola
    midtpunkt Heimdal-Flesland
    midtpunkt Oseberg-Flesland
    midtpunkt Gullfaks-Flesland
    midtpunkt Gullfaks-Florø¸
    midtpunkt Heidrun-Kvernberget
    N7230 W01000
    N7115 W00730
    N6615 W00500
    N6730 W00500
    N6845 W00500
    N7000 W00500
    N7230 W00500
    N6230 W00230
    N6345 W00230
    N6500 W00230
    N6615 W00230
    N6730 W00230
    N7115 W00230
    N5730 E00000
    N5845 E00000
    N6000 E00000
    N6115 E00000
    N6230 E00000
    N6345 E00000
    N6500 E00000
    N6615 E00000
    N6730 E00000
    N6845 E00000
    N7000 E00000
    N7230 E00000
    N7330 E00000
    N5600 E00200
    N5800 E00200
    N6100 E00200
    N6300 E00200
    N5230 E00230
    N5345 E00230
    N5500 E00230
    N5615 E00230
    N5730 E00230
    N5845 E00230
    N6000 E00230
    N6115 E00230
    N6230 E00230
    N6345 E00230
    N6500 E00230
    N6615 E00230
    N6730 E00230
    N7115 E00230
    N5350 E00240
    N5830 E00300
    N6000 E00300
    N5230 E00500
    N5345 E00500
    N5500 E00500
    N5615 E00500
    N5730 E00500
    N5845 E00500
    N6000 E00500
    N6115 E00500
    N6230 E00500
    N6345 E00500
    N6500 E00500
    N6615 E00500
    N6730 E00500
    N6845 E00500
    N7000 E00500
    N7230 E00500
    N7330 E00500
    N6800 E00600
    N5650 E00629
    N5345 E00730
    N5500 E00730
    N5615 E00730
    N5730 E00730
    N5845 E00730
    N6000 E00730
    N6115 E00730
    N6230 E00730
    N6345 E00730
    N6500 E00730
    N6615 E00730
    N6730 E00730
    N7115 E00730
    N5730 E00800
    N5800 E00900
    N5345 E01000
    N5500 E01000
    N5615 E01000
    N5750 E01000
    N5800 E01000
    N5845 E01000
    N6000 E01000
    N6115 E01000
    N6230 E01000
    N6345 E01000
    N6500 E01000
    N6615 E01000
    N6730 E01000
    N6845 E01000
    N7000 E01000
    N7230 E01000
    N7330 E01000
    N5840 E01015
    N5900 E01050
    N5900 E01100
    N6630 E01100
    N5975 E01125
    N5975 E01200
    N6015 E01200
    N5345 E01230
    N5500 E01230
    N5615 E01230
    N5730 E01230
    N5845 E01230
    N6000 E01230
    N6115 E01230
    N6230 E01230
    N6345 E01230
    N6500 E01230
    N6615 E01230
    N6730 E01230
    N7115 E01230
    N6313 E01314
    N5700 E01330
    N6830 E01400
    N5345 E01500
    N5500 E01500
    N5615 E01500
    N5730 E01500
    N5845 E01500
    N6000 E01500
    N6115 E01500
    N6230 E01500
    N6345 E01500
    N6500 E01500
    N6615 E01500
    N6845 E01500
    N6730 E01500
    N7000 E01500
    N7230 E01500
    N7330 E01500
    N7200 E01600
    N6402 E01707
    N6700 E01740
    N5345 E01730
    N5500 E01730
    N5615 E01730
    N5730 E01730
    N5845 E01730
    N6000 E01730
    N6115 E01730
    N6230 E01730
    N6345 E01730
    N6500 E01730
    N6615 E01730
    N6730 E01730
    N7115 E01730
    N6440 E01930
    N5345 E02000
    N5500 E02000
    N5615 E02000
    N5730 E02000
    N5845 E02000
    N6000 E02000
    N6115 E02000
    N6230 E02000
    N6345 E02000
    N6500 E02000
    N6615 E02000
    N6730 E02000
    N6845 E02000
    N7000 E02000
    N7230 E02000
    N7330 E02000
    N6720 E02210
    N5345 E02230
    N5500 E02230
    N5615 E02230
    N5730 E02230
    N5845 E02230
    N6000 E02230
    N6115 E02230
    N6230 E02230
    N6345 E02230
    N6500 E02230
    N6615 E02230
    N6730 E02230
    N7115 E02230
    N6450 E02250
    N7101 E02406
    N7123 E02435
    N6840 E02450
    N5345 E02500
    N5500 E02500
    N5615 E02500
    N5730 E02500
    N5845 E02500
    N6000 E02500
    N6115 E02500
    N6230 E02500
    N6345 E02500
    N6500 E02500
    N6615 E02500
    N6730 E02500
    N6845 E02500
    N7000 E02500
    N7230 E02500
    N7330 E02500
    N7119 E02509
    N7052 E02513
    N7036 E02532
    N7130 E02523
    N7114 E02543
    N7058 E02601
    N5345 E02730
    N5500 E02730
    N5615 E02730
    N5730 E02730
    N5845 E02730
    N6000 E02730
    N6115 E02730
    N6230 E02730
    N6345 E02730
    N6500 E02730
    N6615 E02730
    N6730 E02730
    N7115 E02730
    N5730 E03000
    N6000 E03000
    N6115 E03000
    N6230 E03000
    N6345 E03000
    N6500 E03000
    N6615 E03000
    N6730 E03000
    N6845 E03000
    N7000 E03000
    N7230 E03000
    N7038 E03200
    N6500 E03230
    N6615 E03230
    N6730 E03230
    N7115 E03230
    N7112 E03400
    N6730 E03500
    N6845 E03500
    N7000 E03500
    N7200 E03500
    N7230 E03500
    N7142 E03600
    N7115 E03730
    N7210 E03800
    N7230 E04000
    N7236 E04000
    HJERKINN
    NORDREISA
    TANA
    RUTLEDAL
    NORDFOLDA
    FINNSNES
    SYKKYLVEN
    VINJEORA
    VEGGLI
    ULLENSVANG
    AURLAND
    BLAKSTAD
    BYKLE
    SPYDEBERG
    LEKSVIK
    NAMDALSEID
    JEKTVIK
    STORD SYKEHUS - ENLV
    STJERNOYA
    SKROVA
    DOMBAS
    DALSBYGDA
    TRONDHEIM HELIPORT - ENRT
    KRISTIANSAND SYKEHUS - ENKH
    BERGEN HELIKOPTERPLASS - ENBG
    AHUS - ENLX
    SYKEHUSET ØSTFOLD - XZFR
    TRYSIL FLYPLASS - ENTS
    STAVANGER SENTRALSYKEHUS - ENSX
    GJOVIK - ENZZ
    AAL - ÅL I HALLINGDAL



```python
# Iterate through the names to search for stations we want
for nvcross, name in enumerate(DS.vcross_name.str.decode("latin1")):
    
    # Convert from 0-sized array to scalar string to make searchable
    scalar = str(name.values)

    # Search with uppercase to prevent case sensitivity
    if "Vadsø".upper() in scalar.upper():
        print(nvcross,scalar)
        
    if "ENZV".upper() in scalar.upper():
        print(nvcross,scalar)
```

    122 ENJS-ENZV
    126 SOLA/STAVANGER - 01415/ENZV
    145 VADSØ - ENVD


It is important to note here that there are two types of vertical cross sections in the file: Route forecasts and vertical soundings:
145 VADSØ - ENVD (note here that ENVD is the ICAO-code of Vadsø airport, so this is not a route forecast) is a vertical "sounding", whilst 122 ENJS-ENZV is a route forecast (Johan Sverdrup to Sola). The difference is seen in the vcross_bnds variable:


```python
# 122 ENJS-ENZV

nvcross = 122

xvals = DS.vcross_bnds.isel(nvcross=nvcross).values
# If not route-forecast, reduce list to scalar
if xvals[0] == xvals[1]:
    xvals = xvals[0]
print(xvals)
```

    [27781 27851]



```python
DS.air_temperature_ml.isel(x=xvals,ensemble_member=0,time=0).plot(y="hybrid")
plt.title("Route ENJS - ENZV")
plt.gca().invert_yaxis()

```


![png](Vertical-cross-files_files/Vertical-cross-files_7_0.png)



```python
# 145 VADSØ - ENVD
nvcross = 145

xvals = DS.vcross_bnds.isel(nvcross=nvcross).values
# If not route-forecast, reduce list to scalar
if xvals[0] == xvals[1]:
    xvals = xvals[0]
print(xvals)
```

    27874



```python
DS.air_temperature_ml.isel(x=xvals,ensemble_member=0,time=0).plot(y="hybrid")
plt.title("Vertical profile - Vadsø airport - ENVD")
plt.gca().invert_yaxis()
```


![png](Vertical-cross-files_files/Vertical-cross-files_9_0.png)



```python

```
