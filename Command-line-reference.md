The `mpeghDecoder` command line tool allows the following options:

<dl>
  <dt><strong>-if &lt;infile&gt;</strong></dt>
  <dd>Set the input file to &lt;infile&gt;. The input format is MP4 (MHM1 or MHA1).</dd>

  <dt><strong>-of &lt;outfile&gt;</strong></dt>
  <dd>Set the output file to &lt;outfile&gt;. The output format is 32-bit signed int PCM WAV.</dd>

  <dt><strong>-tl &lt;idx&gt;</strong></dt>
  <dd>Set the CICP index of the desired target layout to &lt;idx&gt; (default 6).</dd>

  <dt><strong>-y &lt;frame&gt;</strong></dt>
  <dd>Start decoding at frame number &lt;frame&gt; (range [0..32767]).</dd>

  <dt><strong>-z &lt;frame&gt;</strong></dt>
  <dd>Stop decoding at frame number &lt;frame&gt; (range [0..32767]).</dd>

  <dt><strong>-h</strong></dt>
  <dd>Show help.</dd>
</dl>
