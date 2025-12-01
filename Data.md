<h2>Dataset Overview</h2>
<p>This repository supports two related label-region detection tasks using <strong>Qwen2-VL-2B</strong>:</p>
<h3>1. Nutrition Table Detection</h3>
<p>Based on the <strong>OpenFoodFacts – Nutrition Table Detection</strong> dataset.</p>
<p>Used to train a bounding-box detector that identifies <strong>nutrition table regions</strong> on product packaging.</p>
<h3>2. Label Text Region Detection</h3>
<p>Based on the <code inline="">LabelRegionDetection.ipynb</code> notebook.</p>
<p>Detects bounding-box regions for:</p>
<ul>
<li>
<p><code inline="">product_name</code></p>
</li>
<li>
<p><code inline="">ingredients</code></p>
</li>
<li>
<p><code inline="">warnings</code></p>
</li>
<li>
<p><code inline="">instructions</code> (usage/directions)</p>
</li>
</ul>
<p>This model is used to localize the parts of a product label needed for downstream OCR and information extraction.</p>
<p>Both tasks are converted into <strong>ChatML-formatted conversations</strong> suitable for Qwen2-VL-2B fine-tuning.</p>
<hr>
<h2>Annotation Formats</h2>
<h3>A. Nutrition Table Detection</h3>
<p>Each sample contains at least one bounding box labeled <code inline="">nutrition_table</code>:</p>
<pre><code class="language-text">nutrition_table:(x1,y1),(x2,y2)
</code></pre>
<p>Where:</p>
<ul>
<li>
<p><code inline="">(x1, y1)</code> = top-left corner</p>
</li>
<li>
<p><code inline="">(x2, y2)</code> = bottom-right corner</p>
</li>
<li>
<p>Coordinates are usually scaled to a fixed range (e.g., 0–1000) to be resolution-independent.</p>
</li>
</ul>
<h3>B. Multi-Region Label Text Detection</h3>
<p>For the general label-region model, each image can contain multiple labeled regions:</p>
<pre><code class="language-text">product_name:(x1,y1),(x2,y2)
ingredients:(x1,y1),(x2,y2)
warnings:(x1,y1),(x2,y2)
instructions:(x1,y1),(x2,y2)
</code></pre>
<p>Not all regions must be present in every sample, but any combination of the above may appear.</p>
<hr>
<h2>ChatML Training Sample</h2>
<p>Each training example is converted into a ChatML-style conversation for Qwen2-VL:</p>
<pre><code class="language-text">&lt;|im_start|&gt;system
You are an object detection assistant. You detect label regions including:
- nutrition_table
- product_name
- ingredients
- warnings
- instructions

Return all bounding boxes using the format:

&lt;|object_det_start|&gt;
label:(x1,y1),(x2,y2)
...
&lt;|object_det_end|&gt;
&lt;|im_end|&gt;

&lt;|im_start|&gt;user
&lt;image&gt;
Identify all label regions.
&lt;|im_end|&gt;

&lt;|im_start|&gt;assistant
&lt;|object_det_start|&gt;
product_name:(120,140),(880,220)
ingredients:(130,300),(900,620)
warnings:(150,650),(880,720)
&lt;|object_det_end|&gt;
&lt;|im_end|&gt;
</code></pre>
<p>This unified format is used for both:</p>
<ul>
<li>
<p>nutrition table detection (label <code inline="">nutrition_table</code>), and</p>
</li>
<li>
<p>generic label text region detection.</p>
</li>
</ul>
<hr>
<h2>Google Drive Dataset Structure</h2>
<p>To keep the dataset organized and reproducible, the training data is stored in Google Drive folders with README files explaining the contents.</p>
<h3>1. Raw Training Data</h3>
<p>Example folder structure:</p>
<pre><code class="language-text">train_data/
  images/
  annotations.jsonl
  README.md
</code></pre>
<p><strong><code inline="">README.md</code> should describe:</strong></p>
<ul>
<li>
<p>Dataset source (e.g., OpenFoodFacts + your custom label-region annotations)</p>
</li>
<li>
<p>Annotation schema (which labels exist: <code inline="">nutrition_table</code>, <code inline="">product_name</code>, <code inline="">ingredients</code>, <code inline="">warnings</code>, <code inline="">instructions</code>)</p>
</li>
<li>
<p>Coordinate scaling (e.g., 0–1000 range)</p>
</li>
<li>
<p>Example annotation entries</p>
</li>
</ul>
<h3>2. ChatML-Converted Dataset</h3>
<p>After preprocessing, data is stored in ChatML-ready format:</p>
<pre><code class="language-text">chatml_dataset/
  train.jsonl
  val.jsonl
  README.md
</code></pre>
<p><strong><code inline="">README.md</code> here should explain:</strong></p>
<ul>
<li>
<p>The structure of each ChatML conversation</p>
</li>
<li>
<p>How system / user / assistant messages are constructed</p>
</li>
<li>
<p>Example entries for:</p>
<ul>
<li>
<p>pure nutrition-table samples</p>
</li>
<li>
<p>multi-region label samples (product name, ingredients, warnings, instructions)</p>
</li>
</ul>
</li>
</ul>
<hr>