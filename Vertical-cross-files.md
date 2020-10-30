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
</style><div class='xr-wrap'><div class='xr-header'><div class='xr-obj-type'>xarray.Dataset</div></div><ul class='xr-sections'><li class='xr-section-item'><input id='section-1aa6df4c-ecc5-4d2c-bf03-5e88905a43db' class='xr-section-summary-in' type='checkbox' disabled ><label for='section-1aa6df4c-ecc5-4d2c-bf03-5e88905a43db' class='xr-section-summary'  title='Expand/collapse section'>Dimensions:</label><div class='xr-section-inline-details'><ul class='xr-dim-list'><li><span class='xr-has-index'>ensemble_member</span>: 30</li><li><span class='xr-has-index'>height0</span>: 1</li><li><span class='xr-has-index'>hybrid</span>: 65</li><li><span>nvcross</span>: 655</li><li><span class='xr-has-index'>time</span>: 62</li><li><span>two</span>: 2</li><li><span class='xr-has-index'>x</span>: 28384</li><li><span class='xr-has-index'>y</span>: 1</li></ul></div><div class='xr-section-details'></div></li><li class='xr-section-item'><input id='section-ca2e1415-aec4-40bd-9cad-22e31c2f64a8' class='xr-section-summary-in' type='checkbox'  checked><label for='section-ca2e1415-aec4-40bd-9cad-22e31c2f64a8' class='xr-section-summary' >Coordinates: <span>(8)</span></label><div class='xr-section-inline-details'></div><div class='xr-section-details'><ul class='xr-var-list'><li class='xr-var-item'><div class='xr-var-name'><span class='xr-has-index'>height0</span></div><div class='xr-var-dims'>(height0)</div><div class='xr-var-dtype'>float32</div><div class='xr-var-preview xr-preview'>0.0</div><input id='attrs-12966483-4833-47d2-91fd-9a47b819dc95' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-12966483-4833-47d2-91fd-9a47b819dc95' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-f55bfdc7-fd05-4405-9269-2b21359ea14a' class='xr-var-data-in' type='checkbox'><label for='data-f55bfdc7-fd05-4405-9269-2b21359ea14a' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>description :</span></dt><dd>height above ground</dd><dt><span>long_name :</span></dt><dd>height</dd><dt><span>positive :</span></dt><dd>up</dd><dt><span>units :</span></dt><dd>m</dd><dt><span>_ChunkSizes :</span></dt><dd>1</dd></dl></div><pre class='xr-var-data'>array([0.], dtype=float32)</pre></li><li class='xr-var-item'><div class='xr-var-name'><span class='xr-has-index'>hybrid</span></div><div class='xr-var-dims'>(hybrid)</div><div class='xr-var-dtype'>float64</div><div class='xr-var-preview xr-preview'>0.009869 0.02961 ... 0.9956 0.9985</div><input id='attrs-73cca28e-8f47-4e23-a34c-84647569dfe6' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-73cca28e-8f47-4e23-a34c-84647569dfe6' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-c2afd135-4022-4e46-b159-ab142a10b489' class='xr-var-data-in' type='checkbox'><label for='data-c2afd135-4022-4e46-b159-ab142a10b489' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>standard_name :</span></dt><dd>atmosphere_hybrid_sigma_pressure_coordinate</dd><dt><span>formula :</span></dt><dd>p(n,k,j,i) = ap(k) + b(k)*ps(n,j,i)</dd><dt><span>formula_terms :</span></dt><dd>ap: ap b: b ps: surface_air_pressure p0: p0</dd><dt><span>long_name :</span></dt><dd>atmosphere_hybrid_sigma_pressure_coordinate</dd><dt><span>positive :</span></dt><dd>down</dd><dt><span>_ChunkSizes :</span></dt><dd>65</dd></dl></div><pre class='xr-var-data'>array([0.009869, 0.029609, 0.049358, 0.069134, 0.088964, 0.108876, 0.128901,
       0.149073, 0.169427, 0.189999, 0.210865, 0.232107, 0.253729, 0.275688,
       0.297939, 0.320439, 0.343144, 0.366009, 0.388991, 0.412046, 0.43513 ,
       0.458198, 0.481207, 0.504113, 0.526872, 0.54944 , 0.571772, 0.593825,
       0.615555, 0.636918, 0.65787 , 0.678367, 0.698365, 0.717819, 0.736687,
       0.754923, 0.772484, 0.789327, 0.805406, 0.820678, 0.8351  , 0.848655,
       0.86138 , 0.873322, 0.884509, 0.894971, 0.904738, 0.91384 , 0.922307,
       0.930172, 0.937464, 0.944216, 0.950461, 0.95623 , 0.961557, 0.966477,
       0.971023, 0.975233, 0.979141, 0.982786, 0.986208, 0.989446, 0.992545,
       0.995552, 0.99852 ])</pre></li><li class='xr-var-item'><div class='xr-var-name'><span class='xr-has-index'>x</span></div><div class='xr-var-dims'>(x)</div><div class='xr-var-dtype'>float64</div><div class='xr-var-preview xr-preview'>0.0 1.0 2.0 ... 2.838e+04 2.838e+04</div><input id='attrs-995cf04d-0982-46ec-8145-2d15bf79b53c' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-995cf04d-0982-46ec-8145-2d15bf79b53c' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-a60ea691-4fb0-412b-b2df-d8f1e39ad773' class='xr-var-data-in' type='checkbox'><label for='data-a60ea691-4fb0-412b-b2df-d8f1e39ad773' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>axis :</span></dt><dd>x</dd><dt><span>long_name :</span></dt><dd>x-coordinate in Cartesian system</dd><dt><span>standard_name :</span></dt><dd>projection_x_coordinate</dd><dt><span>units :</span></dt><dd>1</dd><dt><span>_ChunkSizes :</span></dt><dd>28384</dd></dl></div><pre class='xr-var-data'>array([0.0000e+00, 1.0000e+00, 2.0000e+00, ..., 2.8381e+04, 2.8382e+04,
       2.8383e+04])</pre></li><li class='xr-var-item'><div class='xr-var-name'><span class='xr-has-index'>y</span></div><div class='xr-var-dims'>(y)</div><div class='xr-var-dtype'>float64</div><div class='xr-var-preview xr-preview'>0.0</div><input id='attrs-ce3e4d88-1d02-4548-b5d0-0f1cfd15714c' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-ce3e4d88-1d02-4548-b5d0-0f1cfd15714c' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-a568ab13-a8de-4ab3-a7dc-2aeb24931567' class='xr-var-data-in' type='checkbox'><label for='data-a568ab13-a8de-4ab3-a7dc-2aeb24931567' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>axis :</span></dt><dd>y</dd><dt><span>long_name :</span></dt><dd>y-coordinate in Cartesian system</dd><dt><span>standard_name :</span></dt><dd>projection_y_coordinate</dd><dt><span>units :</span></dt><dd>1</dd><dt><span>_ChunkSizes :</span></dt><dd>1</dd></dl></div><pre class='xr-var-data'>array([0.])</pre></li><li class='xr-var-item'><div class='xr-var-name'><span class='xr-has-index'>ensemble_member</span></div><div class='xr-var-dims'>(ensemble_member)</div><div class='xr-var-dtype'>int32</div><div class='xr-var-preview xr-preview'>0 1 2 3 4 5 6 ... 24 25 26 27 28 29</div><input id='attrs-638e40d9-1de1-4d2e-a021-d345bccf0cd1' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-638e40d9-1de1-4d2e-a021-d345bccf0cd1' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-fd6b2339-fbc4-4247-a8de-4805d3431707' class='xr-var-data-in' type='checkbox'><label for='data-fd6b2339-fbc4-4247-a8de-4805d3431707' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>standard_name :</span></dt><dd>realization</dd><dt><span>_ChunkSizes :</span></dt><dd>30</dd></dl></div><pre class='xr-var-data'>array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11, 12, 13, 14, 15, 16, 17,
       18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29], dtype=int32)</pre></li><li class='xr-var-item'><div class='xr-var-name'><span class='xr-has-index'>time</span></div><div class='xr-var-dims'>(time)</div><div class='xr-var-dtype'>datetime64[ns]</div><div class='xr-var-preview xr-preview'>2020-09-29 ... 2020-10-01T13:00:00</div><input id='attrs-99698a54-7233-4e79-8397-e0ecd56eb4c8' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-99698a54-7233-4e79-8397-e0ecd56eb4c8' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-00ab3956-ff0d-4cfb-beba-6b61eaf7f24d' class='xr-var-data-in' type='checkbox'><label for='data-00ab3956-ff0d-4cfb-beba-6b61eaf7f24d' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>long_name :</span></dt><dd>time</dd><dt><span>standard_name :</span></dt><dd>time</dd><dt><span>_ChunkSizes :</span></dt><dd>1</dd></dl></div><pre class='xr-var-data'>array([&#x27;2020-09-29T00:00:00.000000000&#x27;, &#x27;2020-09-29T01:00:00.000000000&#x27;,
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
      dtype=&#x27;datetime64[ns]&#x27;)</pre></li><li class='xr-var-item'><div class='xr-var-name'><span>latitude</span></div><div class='xr-var-dims'>(y, x)</div><div class='xr-var-dtype'>float32</div><div class='xr-var-preview xr-preview'>...</div><input id='attrs-c1cddeaf-030f-4311-bcbd-53949296e00c' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-c1cddeaf-030f-4311-bcbd-53949296e00c' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-ab8a136d-71ff-4417-a7d6-5763c2f1c70e' class='xr-var-data-in' type='checkbox'><label for='data-ab8a136d-71ff-4417-a7d6-5763c2f1c70e' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>standard_name :</span></dt><dd>latitude</dd><dt><span>long_name :</span></dt><dd>latitude</dd><dt><span>units :</span></dt><dd>degree_north</dd><dt><span>_ChunkSizes :</span></dt><dd>[    1 28384]</dd></dl></div><pre class='xr-var-data'>array([[58.416668, 58.418415, 58.42015 , ..., 58.951912, 60.803844, 60.629818]],
      dtype=float32)</pre></li><li class='xr-var-item'><div class='xr-var-name'><span>longitude</span></div><div class='xr-var-dims'>(y, x)</div><div class='xr-var-dtype'>float32</div><div class='xr-var-preview xr-preview'>...</div><input id='attrs-290a3ea8-21ee-4b6c-a76f-92274e614882' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-290a3ea8-21ee-4b6c-a76f-92274e614882' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-1fe2574c-f257-4dbc-abbb-cb513593c551' class='xr-var-data-in' type='checkbox'><label for='data-1fe2574c-f257-4dbc-abbb-cb513593c551' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>standard_name :</span></dt><dd>longitude</dd><dt><span>long_name :</span></dt><dd>longitude</dd><dt><span>units :</span></dt><dd>degree_east</dd><dt><span>_ChunkSizes :</span></dt><dd>[    1 28384]</dd></dl></div><pre class='xr-var-data'>array([[ 4.      ,  4.042931,  4.085867, ...,  5.731587, 10.679164,  8.566335]],
      dtype=float32)</pre></li></ul></div></li><li class='xr-section-item'><input id='section-9385b663-4341-4639-bd77-adc658eb034b' class='xr-section-summary-in' type='checkbox'  ><label for='section-9385b663-4341-4639-bd77-adc658eb034b' class='xr-section-summary' >Data variables: <span>(15)</span></label><div class='xr-section-inline-details'></div><div class='xr-section-details'><ul class='xr-var-list'><li class='xr-var-item'><div class='xr-var-name'><span>p0</span></div><div class='xr-var-dims'>()</div><div class='xr-var-dtype'>float64</div><div class='xr-var-preview xr-preview'>...</div><input id='attrs-2910e566-e1fe-4f69-9a99-5789d6b9feec' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-2910e566-e1fe-4f69-9a99-5789d6b9feec' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-a87d0e25-fc4f-4b5f-ab53-174327bf2fe4' class='xr-var-data-in' type='checkbox'><label for='data-a87d0e25-fc4f-4b5f-ab53-174327bf2fe4' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>units :</span></dt><dd>Pa</dd></dl></div><pre class='xr-var-data'>array(101325.)</pre></li><li class='xr-var-item'><div class='xr-var-name'><span>ap</span></div><div class='xr-var-dims'>(hybrid)</div><div class='xr-var-dtype'>float64</div><div class='xr-var-preview xr-preview'>...</div><input id='attrs-edd86eb0-5e35-48b0-9a5d-b0eedf1b11fc' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-edd86eb0-5e35-48b0-9a5d-b0eedf1b11fc' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-a41a11a4-b76d-4c59-a602-f7f985bf8e0d' class='xr-var-data-in' type='checkbox'><label for='data-a41a11a4-b76d-4c59-a602-f7f985bf8e0d' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>units :</span></dt><dd>Pa</dd><dt><span>_ChunkSizes :</span></dt><dd>65</dd></dl></div><pre class='xr-var-data'>array([1.000000e+03, 3.000106e+03, 5.001155e+03, 6.956677e+03, 8.772135e+03,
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
       3.367218e-01, 0.000000e+00, 0.000000e+00, 0.000000e+00, 0.000000e+00])</pre></li><li class='xr-var-item'><div class='xr-var-name'><span>b</span></div><div class='xr-var-dims'>(hybrid)</div><div class='xr-var-dtype'>float64</div><div class='xr-var-preview xr-preview'>...</div><input id='attrs-688daea4-b3bc-43b0-9713-5f558ee36215' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-688daea4-b3bc-43b0-9713-5f558ee36215' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-ee75fd78-9e45-4870-9cba-c263a9ab334f' class='xr-var-data-in' type='checkbox'><label for='data-ee75fd78-9e45-4870-9cba-c263a9ab334f' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>units :</span></dt><dd>1</dd><dt><span>_ChunkSizes :</span></dt><dd>65</dd></dl></div><pre class='xr-var-data'>array([0.000000e+00, 0.000000e+00, 0.000000e+00, 4.773400e-04, 2.390190e-03,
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
       9.862043e-01, 9.894460e-01, 9.925449e-01, 9.955522e-01, 9.985196e-01])</pre></li><li class='xr-var-item'><div class='xr-var-name'><span>vcross_name</span></div><div class='xr-var-dims'>(nvcross)</div><div class='xr-var-dtype'>|S64</div><div class='xr-var-preview xr-preview'>...</div><input id='attrs-4ce99a1c-5e07-4094-a9b4-c9bf06b15c22' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-4ce99a1c-5e07-4094-a9b4-c9bf06b15c22' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-e7be348b-73e9-4530-8f37-a3d069a335e7' class='xr-var-data-in' type='checkbox'><label for='data-e7be348b-73e9-4530-8f37-a3d069a335e7' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>bounds :</span></dt><dd>vcross_bnds</dd><dt><span>_ChunkSizes :</span></dt><dd>[655  80]</dd></dl></div><pre class='xr-var-data'>array([b&#x27;(58N;4E)-(58N;14E)&#x27;, b&#x27;(60N;4E)-(60N;14E)&#x27;, b&#x27;(62N;4E)-(62N;20E)&#x27;,
       ..., b&#x27;STAVANGER SENTRALSYKEHUS - ENSX&#x27;, b&#x27;GJOVIK - ENZZ&#x27;,
       b&#x27;AAL - \xc5L I HALLINGDAL&#x27;], dtype=&#x27;|S64&#x27;)</pre></li><li class='xr-var-item'><div class='xr-var-name'><span>vcross_bnds</span></div><div class='xr-var-dims'>(nvcross, two)</div><div class='xr-var-dtype'>int32</div><div class='xr-var-preview xr-preview'>...</div><input id='attrs-d2fd3872-56bc-4d73-ab9d-30338db48647' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-d2fd3872-56bc-4d73-ab9d-30338db48647' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-a303d51e-2a38-4b3c-bb63-788f55c1304e' class='xr-var-data-in' type='checkbox'><label for='data-a303d51e-2a38-4b3c-bb63-788f55c1304e' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>description :</span></dt><dd>start- and end-position (included) in lat- and lon-dimensions for each vert. cross-section</dd><dt><span>_ChunkSizes :</span></dt><dd>[655   2]</dd></dl></div><pre class='xr-var-data'>array([[    0,   232],
       [  233,   454],
       [  455,   787],
       ...,
       [28381, 28381],
       [28382, 28382],
       [28383, 28383]], dtype=int32)</pre></li><li class='xr-var-item'><div class='xr-var-name'><span>specific_humidity_ml</span></div><div class='xr-var-dims'>(time, ensemble_member, hybrid, y, x)</div><div class='xr-var-dtype'>float32</div><div class='xr-var-preview xr-preview'>...</div><input id='attrs-08b489c1-c29b-4b41-a901-06cda2307f97' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-08b489c1-c29b-4b41-a901-06cda2307f97' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-cf6d45d2-5b40-4cfb-ac2c-3a7f0d5e24db' class='xr-var-data-in' type='checkbox'><label for='data-cf6d45d2-5b40-4cfb-ac2c-3a7f0d5e24db' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>long_name :</span></dt><dd>Specific humidity model levels</dd><dt><span>standard_name :</span></dt><dd>specific_humidity</dd><dt><span>units :</span></dt><dd>kg/kg</dd><dt><span>_ChunkSizes :</span></dt><dd>[    1     1    65     1 28384]</dd></dl></div><pre class='xr-var-data'>[3431625600 values with dtype=float32]</pre></li><li class='xr-var-item'><div class='xr-var-name'><span>turbulent_kinetic_energy_ml</span></div><div class='xr-var-dims'>(time, ensemble_member, hybrid, y, x)</div><div class='xr-var-dtype'>float32</div><div class='xr-var-preview xr-preview'>...</div><input id='attrs-1c8d6408-935a-4152-8d5c-6af57f6a0830' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-1c8d6408-935a-4152-8d5c-6af57f6a0830' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-3b320511-a84b-4b10-b0c1-0f962a1af6a9' class='xr-var-data-in' type='checkbox'><label for='data-3b320511-a84b-4b10-b0c1-0f962a1af6a9' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>long_name :</span></dt><dd>Turbulent kinetic energy (TKE)</dd><dt><span>metno_name :</span></dt><dd>turbulent_kinetic_energy</dd><dt><span>units :</span></dt><dd>m^2/s^2</dd><dt><span>_ChunkSizes :</span></dt><dd>[    1     1    65     1 28384]</dd></dl></div><pre class='xr-var-data'>[3431625600 values with dtype=float32]</pre></li><li class='xr-var-item'><div class='xr-var-name'><span>cloud_area_fraction_ml</span></div><div class='xr-var-dims'>(time, ensemble_member, hybrid, y, x)</div><div class='xr-var-dtype'>float32</div><div class='xr-var-preview xr-preview'>...</div><input id='attrs-fac9d632-4492-4656-a1b4-9599e76a2365' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-fac9d632-4492-4656-a1b4-9599e76a2365' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-a30954e9-bdb9-470f-b319-f4d27a21520c' class='xr-var-data-in' type='checkbox'><label for='data-a30954e9-bdb9-470f-b319-f4d27a21520c' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>long_name :</span></dt><dd>Cloud cover in model levels</dd><dt><span>standard_name :</span></dt><dd>cloud_area_fraction</dd><dt><span>units :</span></dt><dd>%</dd><dt><span>_ChunkSizes :</span></dt><dd>[    1     1    65     1 28384]</dd></dl></div><pre class='xr-var-data'>[3431625600 values with dtype=float32]</pre></li><li class='xr-var-item'><div class='xr-var-name'><span>air_temperature_ml</span></div><div class='xr-var-dims'>(time, ensemble_member, hybrid, y, x)</div><div class='xr-var-dtype'>float32</div><div class='xr-var-preview xr-preview'>...</div><input id='attrs-9afedb2c-90e3-4407-b4f0-944bee0903a4' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-9afedb2c-90e3-4407-b4f0-944bee0903a4' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-ff4bd5bf-f56f-4dd7-a744-16c50c7afaab' class='xr-var-data-in' type='checkbox'><label for='data-ff4bd5bf-f56f-4dd7-a744-16c50c7afaab' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>long_name :</span></dt><dd>Air temperature model levels</dd><dt><span>standard_name :</span></dt><dd>air_temperature</dd><dt><span>units :</span></dt><dd>K</dd><dt><span>_ChunkSizes :</span></dt><dd>[    1     1    65     1 28384]</dd></dl></div><pre class='xr-var-data'>[3431625600 values with dtype=float32]</pre></li><li class='xr-var-item'><div class='xr-var-name'><span>x_wind_ml</span></div><div class='xr-var-dims'>(time, ensemble_member, hybrid, y, x)</div><div class='xr-var-dtype'>float32</div><div class='xr-var-preview xr-preview'>...</div><input id='attrs-e4c5bf56-2d58-486a-b8ff-f8aaf8c9ec1f' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-e4c5bf56-2d58-486a-b8ff-f8aaf8c9ec1f' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-b3a89055-771c-4660-bfbd-df7cbfec6c25' class='xr-var-data-in' type='checkbox'><label for='data-b3a89055-771c-4660-bfbd-df7cbfec6c25' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>long_name :</span></dt><dd>Zonal wind model levels</dd><dt><span>standard_name :</span></dt><dd>x_wind</dd><dt><span>units :</span></dt><dd>m/s</dd><dt><span>_ChunkSizes :</span></dt><dd>[    1     1    65     1 28384]</dd></dl></div><pre class='xr-var-data'>[3431625600 values with dtype=float32]</pre></li><li class='xr-var-item'><div class='xr-var-name'><span>y_wind_ml</span></div><div class='xr-var-dims'>(time, ensemble_member, hybrid, y, x)</div><div class='xr-var-dtype'>float32</div><div class='xr-var-preview xr-preview'>...</div><input id='attrs-5cf88c74-1031-4e18-b10f-f6f2a9ae2f72' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-5cf88c74-1031-4e18-b10f-f6f2a9ae2f72' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-ae56a912-762d-445d-a9a5-9394c42c978b' class='xr-var-data-in' type='checkbox'><label for='data-ae56a912-762d-445d-a9a5-9394c42c978b' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>long_name :</span></dt><dd>Meridional wind model levels</dd><dt><span>standard_name :</span></dt><dd>y_wind</dd><dt><span>units :</span></dt><dd>m/s</dd><dt><span>_ChunkSizes :</span></dt><dd>[    1     1    65     1 28384]</dd></dl></div><pre class='xr-var-data'>[3431625600 values with dtype=float32]</pre></li><li class='xr-var-item'><div class='xr-var-name'><span>surface_air_pressure</span></div><div class='xr-var-dims'>(time, ensemble_member, height0, y, x)</div><div class='xr-var-dtype'>float32</div><div class='xr-var-preview xr-preview'>...</div><input id='attrs-4813fc61-5cdb-4a18-86ca-e48e6f890ce1' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-4813fc61-5cdb-4a18-86ca-e48e6f890ce1' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-0bffa9e5-0dac-465c-af23-13d811d1935d' class='xr-var-data-in' type='checkbox'><label for='data-0bffa9e5-0dac-465c-af23-13d811d1935d' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>long_name :</span></dt><dd>Surface air pressure</dd><dt><span>standard_name :</span></dt><dd>surface_air_pressure</dd><dt><span>units :</span></dt><dd>Pa</dd><dt><span>_ChunkSizes :</span></dt><dd>[    1    30     1     1 28384]</dd></dl></div><pre class='xr-var-data'>[52794240 values with dtype=float32]</pre></li><li class='xr-var-item'><div class='xr-var-name'><span>surface_geopotential</span></div><div class='xr-var-dims'>(time, ensemble_member, height0, y, x)</div><div class='xr-var-dtype'>float32</div><div class='xr-var-preview xr-preview'>...</div><input id='attrs-e5706741-30ca-41ba-9905-dc22f005d21d' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-e5706741-30ca-41ba-9905-dc22f005d21d' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-aaf836ab-7055-47e1-a9ac-f7d720948d61' class='xr-var-data-in' type='checkbox'><label for='data-aaf836ab-7055-47e1-a9ac-f7d720948d61' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>long_name :</span></dt><dd>Surface geopotential (fis)</dd><dt><span>standard_name :</span></dt><dd>surface_geopotential</dd><dt><span>units :</span></dt><dd>m^2/s^2</dd><dt><span>_ChunkSizes :</span></dt><dd>[    1    30     1     1 28384]</dd></dl></div><pre class='xr-var-data'>[52794240 values with dtype=float32]</pre></li><li class='xr-var-item'><div class='xr-var-name'><span>upward_air_velocity_ml</span></div><div class='xr-var-dims'>(time, ensemble_member, hybrid, y, x)</div><div class='xr-var-dtype'>float32</div><div class='xr-var-preview xr-preview'>...</div><input id='attrs-e4773a19-615c-4d35-a147-3cc980fc6579' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-e4773a19-615c-4d35-a147-3cc980fc6579' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-31eee8ba-1f64-4db9-8eba-bfb98e091e1d' class='xr-var-data-in' type='checkbox'><label for='data-31eee8ba-1f64-4db9-8eba-bfb98e091e1d' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>long_name :</span></dt><dd>Vertical vind model levels</dd><dt><span>standard_name :</span></dt><dd>upward_air_velocity</dd><dt><span>units :</span></dt><dd>m/s</dd><dt><span>_ChunkSizes :</span></dt><dd>[    1     1    65     1 28384]</dd></dl></div><pre class='xr-var-data'>[3431625600 values with dtype=float32]</pre></li><li class='xr-var-item'><div class='xr-var-name'><span>icing_index_ml</span></div><div class='xr-var-dims'>(time, ensemble_member, hybrid, y, x)</div><div class='xr-var-dtype'>float32</div><div class='xr-var-preview xr-preview'>...</div><input id='attrs-a2a8205b-e951-499c-90c2-e6f5a1fe6769' class='xr-var-attrs-in' type='checkbox' ><label for='attrs-a2a8205b-e951-499c-90c2-e6f5a1fe6769' title='Show/Hide attributes'><svg class='icon xr-icon-file-text2'><use xlink:href='#icon-file-text2'></use></svg></label><input id='data-28f53e50-cddf-4900-b792-8ed95daf0732' class='xr-var-data-in' type='checkbox'><label for='data-28f53e50-cddf-4900-b792-8ed95daf0732' title='Show/Hide data repr'><svg class='icon xr-icon-database'><use xlink:href='#icon-database'></use></svg></label><div class='xr-var-attrs'><dl class='xr-attrs'><dt><span>long_name :</span></dt><dd>Icing index in model levels</dd><dt><span>metno_name :</span></dt><dd>icing_index_ml</dd><dt><span>units :</span></dt><dd>1</dd><dt><span>_ChunkSizes :</span></dt><dd>[    1     1    65     1 28384]</dd></dl></div><pre class='xr-var-data'>[3431625600 values with dtype=float32]</pre></li></ul></div></li><li class='xr-section-item'><input id='section-0ebdaf3d-8d28-4082-bf70-bfb386699fab' class='xr-section-summary-in' type='checkbox'  ><label for='section-0ebdaf3d-8d28-4082-bf70-bfb386699fab' class='xr-section-summary' >Attributes: <span>(17)</span></label><div class='xr-section-inline-details'></div><div class='xr-section-details'><dl class='xr-attrs'><dt><span>Conventions :</span></dt><dd>CF-1.6</dd><dt><span>institution :</span></dt><dd>Norwegian Meteorological Institute, MET Norway</dd><dt><span>creator_url :</span></dt><dd>met.no</dd><dt><span>source :</span></dt><dd>MEPS 2.5km</dd><dt><span>min_time :</span></dt><dd>2020-10-01 12:00:00Z</dd><dt><span>max_time :</span></dt><dd>2020-10-01</dd><dt><span>geospatial_lat_min :</span></dt><dd>49.8</dd><dt><span>geospatial_lat_max :</span></dt><dd>75.2</dd><dt><span>geospatial_lon_min :</span></dt><dd>18.1</dd><dt><span>geospatial_lon_max :</span></dt><dd>54.2</dd><dt><span>references :</span></dt><dd>unknown</dd><dt><span>license :</span></dt><dd>https://www.met.no/en/free-meteorological-data/Licensing-and-crediting</dd><dt><span>comment :</span></dt><dd>none</dd><dt><span>history :</span></dt><dd>2020-09-28T21:23:03 creation by fimex</dd><dt><span>DODS.strlen :</span></dt><dd>80</dd><dt><span>DODS.dimName :</span></dt><dd>nvcross_strlen</dd><dt><span>DODS_EXTRA.Unlimited_Dimension :</span></dt><dd>time</dd></dl></div></li></ul></div></div>




```python
# Decode from Latin1 due to æ,ø,å chars and print all vcross
for name in DS.vcross_name.str.decode("latin1"):
    #print(name.values)
    pass
```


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
