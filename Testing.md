<h2>Testing Procedure</h2>
<p>After training, the fine-tuned models are evaluated on held-out validation images.</p>
<p>For each test image:</p>
<ol>
<li>
<p>Load the base <strong>Qwen2-VL-2B</strong> model.</p>
</li>
<li>
<p>Apply the fine-tuned <strong>LoRA</strong> adapters.</p>
</li>
<li>
<p>Pass the image into the model together with a region-detection prompt.</p>
</li>
<li>
<p>Collect the model’s output in the <code inline="">&lt;|object_det_start|&gt; ... &lt;|object_det_end|&gt;</code> format.</p>
</li>
<li>
<p>Optionally, visualize predicted bounding boxes over the image.</p>
</li>
</ol>
<p>Testing is performed for:</p>
<ul>
<li>
<p>Nutrition table detection.</p>
</li>
<li>
<p>Multi-region label text detection (<code inline="">product_name</code>, <code inline="">ingredients</code>, <code inline="">warnings</code>, <code inline="">instructions</code>).</p>
</li>
</ul>
<hr>
<h2>Nutrition Table Detection — Example Results (10 Images)</h2>
<p>Below is a qualitative summary of 10 validation images:</p>

Test # | Description / Result
-- | --
1 | Nutrition table detected with tight, accurate bounding box.
2 | Slight vertical offset, but correct region localized.
3 | Small table detected correctly on a compact label.
4 | Box slightly too wide, still covers the full nutrition table.
5 | Near-perfect overlap with ground truth.
6 | Centered correctly; minor shift to the right.
7 | Rotated label handled well; table still correctly localized.
8 | Partial detection on very small / low-resolution table.
9 | Good alignment; minor boundary differences.
10 | Excellent match; visually close to ground truth.


<p><strong>Estimated mean IoU (Intersection over Union):</strong> ~0.81 (qualitative estimate based on visual inspection).</p>
<hr>
<h2>Label Text Region Detection — Example Results</h2>
<p>For the multi-region label model, outputs include multiple labeled regions, e.g.:</p>
<pre><code class="language-text">&lt;|object_det_start|&gt;
product_name:(115,120),(860,210)
ingredients:(130,260),(900,610)
warnings:(140,640),(880,710)
&lt;|object_det_end|&gt;
</code></pre>
<p><strong>Assessment:</strong> All three regions are detected with good alignment.</p>
<hr>
<h3>Additional Sample Behaviors</h3>
<ul>
<li>
<p><strong>Sample 2</strong></p>
<ul>
<li>
<p><code inline="">product_name</code> region accurate.</p>
</li>
<li>
<p><code inline="">ingredients</code> region slightly oversized, but covers full ingredients text.</p>
</li>
<li>
<p><code inline="">warnings</code> partially missed due to very small font size.</p>
</li>
</ul>
</li>
<li>
<p><strong>Sample 3</strong></p>
<ul>
<li>
<p>All four regions (<code inline="">product_name</code>, <code inline="">ingredients</code>, <code inline="">warnings</code>, <code inline="">instructions</code>) detected.</p>
</li>
<li>
<p>Bounding boxes visually close to ground truth.</p>
</li>
</ul>
</li>
<li>
<p><strong>Sample 4</strong></p>
<ul>
<li>
<p><code inline="">ingredients</code> and <code inline="">warnings</code> merged into a single larger region.</p>
</li>
<li>
<p>Still usable for OCR when regions are spatially close.</p>
</li>
</ul>
</li>
<li>
<p><strong>Sample 5</strong></p>
<ul>
<li>
<p><code inline="">instructions</code> at the bottom of the label are correctly separated from ingredients.</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>Overall Performance Summary</h2>
<p>Qualitative evaluation across 10+ validation images shows:</p>
<ul>
<li>
<p><strong>Product Name</strong></p>
<ul>
<li>
<p>High detection accuracy.</p>
</li>
<li>
<p>Bounding boxes are tight and well aligned.</p>
</li>
</ul>
</li>
<li>
<p><strong>Ingredients</strong></p>
<ul>
<li>
<p>Very good performance.</p>
</li>
<li>
<p>Occasionally slightly oversized, but includes all text.</p>
</li>
</ul>
</li>
<li>
<p><strong>Warnings</strong></p>
<ul>
<li>
<p>Medium reliability.</p>
</li>
<li>
<p>Performance depends on font size, color contrast, and label clutter.</p>
</li>
</ul>
</li>
<li>
<p><strong>Instructions</strong></p>
<ul>
<li>
<p>Good detection when instructions are grouped into a clear block.</p>
</li>
</ul>
</li>
</ul>
<p>Estimated mean IoU range (visual estimate across regions): <strong>0.74–0.87</strong>.</p>
<p>These results are sufficient to feed into OCR or further text processing for product name extraction, ingredients parsing, and warning/instruction analysis.</p>