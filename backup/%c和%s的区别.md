<html>
<body>
<!--StartFragment--><div><div><article><div><div><div><div><div><div><p dir="ltr"><code dir="ltr">c</code> 处理<strong>单个字符</strong>，<code dir="ltr">%s</code> 处理<strong>字符串</strong>。</p>
<div><div dir="ltr"><div><span><span></span></span></div><div>c</div><div><pre><code class="language-c" style="white-space: pre;"><span><span>char</span> ch = <span>'A'</span>;
<span>char</span> str[<span>20</span>] = <span>"Hello"</span>;

<span>printf</span>(<span>"%c</span><span>\n</span><span>"</span>, ch);      <span>// 输出 A
</span><span>printf</span>(<span>"%s</span><span>\n</span><span>"</span>, str);     <span>// 输出 Hello
</span><span>printf</span>(<span>"%c</span><span>\n</span><span>"</span>, str[<span>0</span>]);  <span>// 输出 H</span></span></code></pre></div></div></div>
<div dir="ltr">
  | %c | %s
-- | -- | --
printf 传什么 | 一个字符，如 ch | 字符串首地址，如 str
scanf 传什么 | &ch | str（数组名本身就是地址，不加 &）
读写范围 | 只有 1 个字符 | 一直到 '\0' 为止
scanf 遇到空格、回车 | 照样读进来 | 默认跳过开头的，读到下一个就停

</div>
<p dir="ltr"><strong>常见的坑</strong></p>
<ul dir="ltr">
<li><code dir="ltr">'A'</code> 是字符，用 <code dir="ltr">%c</code>；<code dir="ltr">"A"</code> 是字符串，实际占两个字节（<code dir="ltr">'A'</code> 和 <code dir="ltr">'\0'</code>），用 <code dir="ltr">%s</code>。</li>
<li>连续用 <code dir="ltr">scanf</code> 读字符时，<code dir="ltr">%c</code> 可能读到上次留下的回车。写成 <code dir="ltr">scanf(" %c", &amp;ch);</code>（<code dir="ltr">%c</code> 前加空格）就能解决。</li>
<li>用 <code dir="ltr">%s</code> 读入时最好限制长度，比如 <code dir="ltr">char str[20];</code> 配 <code dir="ltr">scanf("%19s", str);</code>，防止数组越界。</li>
</ul></div></div></div></div><div><div><span></span></div></div></div></div><span></span></article></div></div><!--EndFragment-->
</body>
</html>