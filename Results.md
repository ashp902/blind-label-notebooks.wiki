<h1>Results</h1>
<h2>Training Setup</h2>
<p>Both notebooks in this repository share a similar training configuration:</p>
<ul>
<li>
<p><strong>Base model:</strong> Qwen2-VL-2B (vision-language model)</p>
</li>
<li>
<p><strong>Fine-tuning method:</strong> QLoRA (4-bit quantization)</p>
</li>
<li>
<p><strong>Trainer:</strong> <code inline="">trl.SFTTrainer</code></p>
</li>
<li>
<p><strong>Objective:</strong> token-level sequence loss over ChatML outputs</p>
</li>
</ul>
<p>Tasks:</p>
<ol>
<li>
<p>Nutrition table region detection</p>
</li>
<li>
<p>Label text region detection (<code inline="">product_name</code>, <code inline="">ingredients</code>, <code inline="">warnings</code>, <code inline="">instructions</code>)</p>
</li>
</ol>
<p>By using QLoRA, the model can be fine-tuned on a single consumer GPU (e.g., RTX 3090/4090).</p>
<hr>
<h2>TensorBoard Training Curves</h2>
<p>During training, logs are written for visualization in TensorBoard. The key curves are:</p>
<h3>1. Training Loss</h3>
<ul>
<li>
<p>Loss starts relatively high and decreases smoothly over time.</p>
</li>
<li>
<p>Early steps focus on learning the <strong>output format</strong> (e.g., <code inline="">&lt;|object_det_start|&gt;</code>, labels, parentheses).</p>
</li>
<li>
<p>Later steps refine coordinate predictions and reduce mismatches in bounding-box tokens.</p>
</li>
</ul>
<p>Typical pattern:</p>
<ul>
<li>
<p>Rapid loss drop in the first few hundred steps.</p>
</li>
<li>
<p>Gradual stabilization as the model converges.</p>
</li>
</ul>
<h3>2. Structure / Token Accuracy (Qualitative)</h3>
<p>Because the task is sequence-based, “accuracy” is measured through:</p>
<ul>
<li>
<p>Correct label prediction (<code inline="">nutrition_table</code>, <code inline="">product_name</code>, etc.)</p>
</li>
<li>
<p>Proper structure with <code inline="">&lt;|object_det_start|&gt;</code>, <code inline="">&lt;|object_det_end|&gt;</code></p>
</li>
<li>
<p>Well-formed coordinate tokens</p>
</li>
</ul>
<p>For both tasks, the model quickly learns:</p>
<ul>
<li>
<p>The correct label vocabulary</p>
</li>
<li>
<p>Proper structured output format</p>
</li>
</ul>
<hr>
<h2>Task-Specific Observations</h2>
<h3>Nutrition Table Detection</h3>
<ul>
<li>
<p>Bounding-box format learned quickly.</p>
</li>
<li>
<p>Model becomes good at localizing rectangular regions that contain nutrition tables.</p>
</li>
<li>
<p>Most errors are small shifts or slightly too-large / too-small boxes.</p>
</li>
</ul>
<h3>Label Text Region Detection</h3>
<ul>
<li>
<p><strong>product_name</strong> and <strong>ingredients</strong> are the easiest to learn:</p>
<ul>
<li>
<p>Usually larger, high-contrast text blocks.</p>
</li>
</ul>
</li>
<li>
<p><strong>warnings</strong> and <strong>instructions</strong>:</p>
<ul>
<li>
<p>Often smaller or lower contrast.</p>
</li>
<li>
<p>Sometimes placed near edges or in dense text areas.</p>
</li>
<li>
<p>Slightly higher error rate, but still usable for downstream OCR alignment.</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>GPU Utilization</h2>
<p>With QLoRA and 4-bit quantization:</p>
<ul>
<li>
<p>Approx. VRAM usage: <strong>~12–14 GB</strong> for training.</p>
</li>
<li>
<p>Training is feasible on a single high-end consumer GPU.</p>
</li>
</ul>
<hr>
<h2>Summary</h2>
<p>The model:</p>
<ul>
<li>
<p>Successfully learns a unified detection format for:</p>
<ul>
<li>
<p><code inline="">nutrition_table</code></p>
</li>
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
<p><code inline="">instructions</code></p>
</li>
</ul>
</li>
<li>
<p>Converges smoothly with QLoRA.</p>
</li>
<li>
<p>Produces structured outputs that are compatible with downstream OCR and text extraction pipelines.</p>
</li>
</ul>
<hr>