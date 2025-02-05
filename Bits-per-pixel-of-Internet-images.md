The 2024 Web Almanac has a "Bits per pixel" section:  
[https://almanac.httparchive.org/en/2024/media\#bits-per-pixel](https://almanac.httparchive.org/en/2024/media#bits-per-pixel)

It shows aggregated statistics about the compression ratio. But the distribution is across all formats, and only the median is shown for each format.

Here is an excerpt regarding AVIF:  
*"The median AVIF’s bits-per-pixel went up from approximately 1.0 in 2022 to around 1.4 bits per pixel in 2024—an increase of 47%. Funnily enough, we hypothesize the same root cause. The current, diverse crop of AVIF encoders is likely making different quality/filesize tradeoffs, sacrificing less quality at default settings than AOM’s official libavif encoder was two years ago."*  

While the hypothesized root cause may be correct, it is hard to draw conclusions with this level of abstraction.  
This page is an exploration to obtain more fine-grained results from the same data source, the HTTPArchive:  
[https://httparchive.org/](https://httparchive.org/)

# Megapixels buckets

Sorting images by dimensions is a first step.  
A megapixel is defined as 1,000,000 pixels here.

## 2024

### Desktop

<table>
    <tr>
        <th rowspan=2></th>
        <th colspan=4>JPEG</th>
        <th colspan=4>WebP</th>
        <th colspan=4>AVIF</th>
    </tr>
    <tr>
        <th rowspan=2>Sample size</th>
        <th colspan=3>bpp at percentile</th>
        <th rowspan=2>Sample size</th>
        <th colspan=3>bpp at percentile</th>
        <th rowspan=2>Sample size</th>
        <th colspan=3>bpp at percentile</th>
    </tr>
    <tr>
        <th>Megapixels</th>
        <th>10th</th>
        <th>50th</th>
        <th>90th</th>
        <th>10th</th>
        <th>50th</th>
        <th>90th</th>
        <th>10th</th>
        <th>50th</th>
        <th>90th</th>
    </tr>
    <tr>
        <td>]0.0:0.1]</td>
        <td>14,319,104</td>
        <td>1.03</td>
        <td>3.07</td>
        <td>11.54</td>
        <td>25,818,210</td>
        <td>0.49</td>
        <td>1.69</td>
        <td>6.75</td>
        <td>3,303,795</td>
        <td>0.58</td>
        <td>1.63</td>
        <td>4.36</td>
    </tr>
    <tr>
        <td>]0.1:0.2]</td>
        <td>3,930,652</td>
        <td>0.68</td>
        <td>2.07</td>
        <td>6.60</td>
        <td>6,787,726</td>
        <td>0.28</td>
        <td>1.04</td>
        <td>2.99</td>
        <td>341,594</td>
        <td>0.24</td>
        <td>0.78</td>
        <td>1.98</td>
    </tr>
    <tr>
        <td>]0.2:0.3]</td>
        <td>2,622,207</td>
        <td>0.60</td>
        <td>1.95</td>
        <td>6.25</td>
        <td>4,671,647</td>
        <td>0.24</td>
        <td>0.85</td>
        <td>2.74</td>
        <td>235,638</td>
        <td>0.20</td>
        <td>0.65</td>
        <td>1.64</td>
    </tr>
    <tr>
        <td>]0.3:0.4]</td>
        <td>1,828,927</td>
        <td>0.58</td>
        <td>1.84</td>
        <td>5.88</td>
        <td>2,550,373</td>
        <td>0.25</td>
        <td>0.85</td>
        <td>2.58</td>
        <td>132,415</td>
        <td>0.14</td>
        <td>0.53</td>
        <td>1.53</td>
    </tr>
    <tr>
        <td>]0.4:0.5]</td>
        <td>1,270,873</td>
        <td>0.57</td>
        <td>1.80</td>
        <td>5.75</td>
        <td>1,601,033</td>
        <td>0.25</td>
        <td>0.84</td>
        <td>2.54</td>
        <td>70,478</td>
        <td>0.14</td>
        <td>0.53</td>
        <td>1.38</td>
    </tr>
    <tr>
        <td>]0.5:0.6]</td>
        <td>821,690</td>
        <td>0.54</td>
        <td>1.71</td>
        <td>5.53</td>
        <td>1,144,004</td>
        <td>0.23</td>
        <td>0.79</td>
        <td>2.56</td>
        <td>54,462</td>
        <td>0.12</td>
        <td>0.50</td>
        <td>1.36</td>
    </tr>
    <tr>
        <td>]0.6:0.7]</td>
        <td>892,690</td>
        <td>0.44</td>
        <td>1.52</td>
        <td>5.06</td>
        <td>1,243,037</td>
        <td>0.21</td>
        <td>0.69</td>
        <td>2.11</td>
        <td>69,695</td>
        <td>0.13</td>
        <td>0.56</td>
        <td>1.47</td>
    </tr>
    <tr>
        <td>]0.7:0.8]</td>
        <td>601,017</td>
        <td>0.49</td>
        <td>1.56</td>
        <td>4.97</td>
        <td>800,376</td>
        <td>0.23</td>
        <td>0.77</td>
        <td>2.40</td>
        <td>43,317</td>
        <td>0.10</td>
        <td>0.46</td>
        <td>1.40</td>
    </tr>
    <tr>
        <td>]0.8:0.9]</td>
        <td>407,706</td>
        <td>0.45</td>
        <td>1.54</td>
        <td>4.87</td>
        <td>609,273</td>
        <td>0.20</td>
        <td>0.70</td>
        <td>2.19</td>
        <td>34,668</td>
        <td>0.09</td>
        <td>0.50</td>
        <td>1.48</td>
    </tr>
    <tr>
        <td>]0.9:1.0]</td>
        <td>474,084</td>
        <td>0.38</td>
        <td>1.44</td>
        <td>4.78</td>
        <td>682,631</td>
        <td>0.20</td>
        <td>0.67</td>
        <td>2.10</td>
        <td>41,268</td>
        <td>0.08</td>
        <td>0.45</td>
        <td>1.28</td>
    </tr>
    <tr>
        <td>]1.0:2.0]</td>
        <td>2,163,602</td>
        <td>0.37</td>
        <td>1.33</td>
        <td>4.35</td>
        <td>3,709,513</td>
        <td>0.16</td>
        <td>0.59</td>
        <td>1.89</td>
        <td>227,518</td>
        <td>0.07</td>
        <td>0.42</td>
        <td>1.19</td>
    </tr>
    <tr>
        <td>]2.0:3.0]</td>
        <td>747,884</td>
        <td>0.24</td>
        <td>1.13</td>
        <td>3.69</td>
        <td>1,348,198</td>
        <td>0.12</td>
        <td>0.49</td>
        <td>1.53</td>
        <td>80,685</td>
        <td>0.04</td>
        <td>0.31</td>
        <td>1.04</td>
    </tr>
    <tr>
        <td>]3.0:4.0]</td>
        <td>218,241</td>
        <td>0.18</td>
        <td>1.03</td>
        <td>3.23</td>
        <td>523,601</td>
        <td>0.03</td>
        <td>0.26</td>
        <td>1.13</td>
        <td>36,173</td>
        <td>0.01</td>
        <td>0.03</td>
        <td>0.58</td>
    </tr>
    <tr>
        <td>]4.0:5.0]</td>
        <td>175,504</td>
        <td>0.23</td>
        <td>0.97</td>
        <td>2.77</td>
        <td>339,405</td>
        <td>0.06</td>
        <td>0.29</td>
        <td>1.05</td>
        <td>13,822</td>
        <td>0.01</td>
        <td>0.15</td>
        <td>0.70</td>
    </tr>
    <tr>
        <td>]5.0:6.0]</td>
        <td>58,806</td>
        <td>0.19</td>
        <td>1.01</td>
        <td>3.39</td>
        <td>126,643</td>
        <td>0.05</td>
        <td>0.24</td>
        <td>1.02</td>
        <td>5,856</td>
        <td>0.01</td>
        <td>0.15</td>
        <td>0.72</td>
    </tr>
    <tr>
        <td>]6.0:7.0]</td>
        <td>54,147</td>
        <td>0.02</td>
        <td>0.89</td>
        <td>3.40</td>
        <td>68,500</td>
        <td>0.05</td>
        <td>0.25</td>
        <td>0.98</td>
        <td>3,481</td>
        <td>0.01</td>
        <td>0.17</td>
        <td>0.75</td>
    </tr>
    <tr>
        <td>]7.0:8.0]</td>
        <td>34,228</td>
        <td>0.24</td>
        <td>1.21</td>
        <td>3.54</td>
        <td>26,946</td>
        <td>0.06</td>
        <td>0.30</td>
        <td>1.17</td>
        <td>1,801</td>
        <td>0.02</td>
        <td>0.20</td>
        <td>0.75</td>
    </tr>
    <tr>
        <td>]8.0:9.0]</td>
        <td>44,330</td>
        <td>0.16</td>
        <td>0.92</td>
        <td>3.48</td>
        <td>26,982</td>
        <td>0.06</td>
        <td>0.28</td>
        <td>1.04</td>
        <td>2,127</td>
        <td>0.03</td>
        <td>0.21</td>
        <td>0.87</td>
    </tr>
    <tr>
        <td>]9.0:10.0]</td>
        <td>32,477</td>
        <td>0.23</td>
        <td>1.14</td>
        <td>3.44</td>
        <td>25,824</td>
        <td>0.07</td>
        <td>0.30</td>
        <td>1.03</td>
        <td>2,402</td>
        <td>0.03</td>
        <td>0.13</td>
        <td>0.65</td>
    </tr>
    <tr>
        <td>]10.0:11.0]</td>
        <td>18,013</td>
        <td>0.23</td>
        <td>1.13</td>
        <td>3.67</td>
        <td>12,157</td>
        <td>0.05</td>
        <td>0.27</td>
        <td>0.95</td>
        <td>924</td>
        <td>0.05</td>
        <td>0.20</td>
        <td>0.65</td>
    </tr>
    <tr>
        <td>]11.0:12.0]</td>
        <td>15,763</td>
        <td>0.19</td>
        <td>0.91</td>
        <td>3.51</td>
        <td>12,237</td>
        <td>0.05</td>
        <td>0.26</td>
        <td>0.98</td>
        <td>988</td>
        <td>0.05</td>
        <td>0.26</td>
        <td>1.04</td>
    </tr>
    <tr>
        <td>]12.0:13.0]</td>
        <td>46,731</td>
        <td>0.22</td>
        <td>1.36</td>
        <td>3.24</td>
        <td>20,145</td>
        <td>0.08</td>
        <td>0.40</td>
        <td>1.19</td>
        <td>1,263</td>
        <td>0.05</td>
        <td>0.28</td>
        <td>0.89</td>
    </tr>
    <tr>
        <td>]13.0:∞[</td>
        <td>145,243</td>
        <td>0.16</td>
        <td>0.89</td>
        <td>3.53</td>
        <td>74,064</td>
        <td>0.03</td>
        <td>0.17</td>
        <td>0.75</td>
        <td>4,371</td>
        <td>0.01</td>
        <td>0.13</td>
        <td>0.61</td>
    </tr>
</table>

### Mobile

<table>
    <tr>
        <th rowspan=2></th>
        <th colspan=4>JPEG</th>
        <th colspan=4>WebP</th>
        <th colspan=4>AVIF</th>
    </tr>
    <tr>
        <th rowspan=2>Sample size</th>
        <th colspan=3>bpp at percentile</th>
        <th rowspan=2>Sample size</th>
        <th colspan=3>bpp at percentile</th>
        <th rowspan=2>Sample size</th>
        <th colspan=3>bpp at percentile</th>
    </tr>
    <tr>
        <th>Megapixels</th>
        <th>10th</th>
        <th>50th</th>
        <th>90th</th>
        <th>10th</th>
        <th>50th</th>
        <th>90th</th>
        <th>10th</th>
        <th>50th</th>
        <th>90th</th>
    </tr>
    <tr>
        <td>]0.0:0.1]</td>
        <td>15,491,722</td>
        <td>1.00</td>
        <td>3.03</td>
        <td>11.47</td>
        <td>31,888,655</td>
        <td>0.56</td>
        <td>2.15</td>
        <td>10.36</td>
        <td>2,962,458</td>
        <td>0.59</td>
        <td>1.95</td>
        <td>8.83</td>
    </tr>
    <tr>
        <td>]0.1:0.2]</td>
        <td>4,593,862</td>
        <td>0.49</td>
        <td>2.00</td>
        <td>6.45</td>
        <td>8,173,893</td>
        <td>0.28</td>
        <td>1.18</td>
        <td>5.48</td>
        <td>273,858</td>
        <td>0.22</td>
        <td>0.73</td>
        <td>2.16</td>
    </tr>
    <tr>
        <td>]0.2:0.3]</td>
        <td>3,169,941</td>
        <td>0.60</td>
        <td>1.96</td>
        <td>6.10</td>
        <td>5,920,382</td>
        <td>0.24</td>
        <td>0.83</td>
        <td>2.77</td>
        <td>202,539</td>
        <td>0.22</td>
        <td>0.71</td>
        <td>1.87</td>
    </tr>
    <tr>
        <td>]0.3:0.4]</td>
        <td>2,192,025</td>
        <td>0.58</td>
        <td>1.79</td>
        <td>5.77</td>
        <td>2,835,247</td>
        <td>0.25</td>
        <td>0.84</td>
        <td>2.70</td>
        <td>106,654</td>
        <td>0.15</td>
        <td>0.58</td>
        <td>1.62</td>
    </tr>
    <tr>
        <td>]0.4:0.5]</td>
        <td>1,616,813</td>
        <td>0.58</td>
        <td>1.72</td>
        <td>5.55</td>
        <td>1,886,377</td>
        <td>0.26</td>
        <td>0.84</td>
        <td>2.61</td>
        <td>62,121</td>
        <td>0.18</td>
        <td>0.61</td>
        <td>1.65</td>
    </tr>
    <tr>
        <td>]0.5:0.6]</td>
        <td>1,062,946</td>
        <td>0.54</td>
        <td>1.64</td>
        <td>5.35</td>
        <td>1,450,239</td>
        <td>0.24</td>
        <td>0.78</td>
        <td>2.70</td>
        <td>61,852</td>
        <td>0.17</td>
        <td>0.56</td>
        <td>1.60</td>
    </tr>
    <tr>
        <td>]0.6:0.7]</td>
        <td>1,172,916</td>
        <td>0.46</td>
        <td>1.47</td>
        <td>4.75</td>
        <td>1,688,866</td>
        <td>0.20</td>
        <td>0.66</td>
        <td>2.09</td>
        <td>72,114</td>
        <td>0.17</td>
        <td>0.63</td>
        <td>1.62</td>
    </tr>
    <tr>
        <td>]0.7:0.8]</td>
        <td>755,590</td>
        <td>0.51</td>
        <td>1.51</td>
        <td>4.78</td>
        <td>947,411</td>
        <td>0.26</td>
        <td>0.80</td>
        <td>2.42</td>
        <td>45,479</td>
        <td>0.14</td>
        <td>0.50</td>
        <td>1.42</td>
    </tr>
    <tr>
        <td>]0.8:0.9]</td>
        <td>487,767</td>
        <td>0.46</td>
        <td>1.51</td>
        <td>4.68</td>
        <td>631,111</td>
        <td>0.21</td>
        <td>0.70</td>
        <td>2.26</td>
        <td>34,771</td>
        <td>0.17</td>
        <td>0.56</td>
        <td>1.70</td>
    </tr>
    <tr>
        <td>]0.9:1.0]</td>
        <td>537,438</td>
        <td>0.42</td>
        <td>1.43</td>
        <td>4.69</td>
        <td>591,732</td>
        <td>0.20</td>
        <td>0.67</td>
        <td>2.21</td>
        <td>38,564</td>
        <td>0.17</td>
        <td>0.55</td>
        <td>1.56</td>
    </tr>
    <tr>
        <td>]1.0:2.0]</td>
        <td>2,397,997</td>
        <td>0.39</td>
        <td>1.30</td>
        <td>4.22</td>
        <td>2,939,050</td>
        <td>0.15</td>
        <td>0.56</td>
        <td>1.92</td>
        <td>157,157</td>
        <td>0.12</td>
        <td>0.42</td>
        <td>1.21</td>
    </tr>
    <tr>
        <td>]2.0:3.0]</td>
        <td>728,090</td>
        <td>0.33</td>
        <td>1.18</td>
        <td>3.81</td>
        <td>683,120</td>
        <td>0.13</td>
        <td>0.47</td>
        <td>1.62</td>
        <td>35,133</td>
        <td>0.09</td>
        <td>0.39</td>
        <td>1.26</td>
    </tr>
    <tr>
        <td>]3.0:4.0]</td>
        <td>221,220</td>
        <td>0.23</td>
        <td>1.06</td>
        <td>3.29</td>
        <td>210,873</td>
        <td>0.09</td>
        <td>0.40</td>
        <td>1.41</td>
        <td>9,245</td>
        <td>0.04</td>
        <td>0.26</td>
        <td>0.98</td>
    </tr>
    <tr>
        <td>]4.0:5.0]</td>
        <td>181,401</td>
        <td>0.26</td>
        <td>1.00</td>
        <td>2.87</td>
        <td>211,687</td>
        <td>0.08</td>
        <td>0.33</td>
        <td>1.12</td>
        <td>5,606</td>
        <td>0.06</td>
        <td>0.25</td>
        <td>0.92</td>
    </tr>
    <tr>
        <td>]5.0:6.0]</td>
        <td>66,771</td>
        <td>0.00</td>
        <td>0.97</td>
        <td>3.32</td>
        <td>62,227</td>
        <td>0.07</td>
        <td>0.31</td>
        <td>1.11</td>
        <td>2,965</td>
        <td>0.07</td>
        <td>0.29</td>
        <td>1.03</td>
    </tr>
    <tr>
        <td>]6.0:7.0]</td>
        <td>56,167</td>
        <td>0.19</td>
        <td>0.94</td>
        <td>3.46</td>
        <td>53,379</td>
        <td>0.06</td>
        <td>0.29</td>
        <td>1.01</td>
        <td>1,851</td>
        <td>0.04</td>
        <td>0.24</td>
        <td>0.89</td>
    </tr>
    <tr>
        <td>]7.0:8.0]</td>
        <td>38,476</td>
        <td>0.23</td>
        <td>1.19</td>
        <td>3.55</td>
        <td>24,756</td>
        <td>0.07</td>
        <td>0.32</td>
        <td>1.20</td>
        <td>1,086</td>
        <td>0.07</td>
        <td>0.27</td>
        <td>0.75</td>
    </tr>
    <tr>
        <td>]8.0:9.0]</td>
        <td>49,345</td>
        <td>0.24</td>
        <td>0.93</td>
        <td>3.48</td>
        <td>29,251</td>
        <td>0.06</td>
        <td>0.27</td>
        <td>1.05</td>
        <td>1,545</td>
        <td>0.04</td>
        <td>0.23</td>
        <td>0.91</td>
    </tr>
    <tr>
        <td>]9.0:10.0]</td>
        <td>37,847</td>
        <td>0.18</td>
        <td>1.08</td>
        <td>3.36</td>
        <td>25,421</td>
        <td>0.07</td>
        <td>0.30</td>
        <td>1.08</td>
        <td>1,815</td>
        <td>0.03</td>
        <td>0.13</td>
        <td>0.63</td>
    </tr>
    <tr>
        <td>]10.0:11.0]</td>
        <td>19,489</td>
        <td>0.24</td>
        <td>1.13</td>
        <td>3.68</td>
        <td>12,843</td>
        <td>0.07</td>
        <td>0.28</td>
        <td>0.97</td>
        <td>528</td>
        <td>0.05</td>
        <td>0.24</td>
        <td>0.84</td>
    </tr>
    <tr>
        <td>]11.0:12.0]</td>
        <td>17,863</td>
        <td>0.21</td>
        <td>0.89</td>
        <td>3.53</td>
        <td>13,241</td>
        <td>0.05</td>
        <td>0.27</td>
        <td>0.97</td>
        <td>588</td>
        <td>0.08</td>
        <td>0.28</td>
        <td>1.11</td>
    </tr>
    <tr>
        <td>]12.0:13.0]</td>
        <td>56,953</td>
        <td>0.18</td>
        <td>1.32</td>
        <td>3.27</td>
        <td>23,260</td>
        <td>0.09</td>
        <td>0.42</td>
        <td>1.21</td>
        <td>853</td>
        <td>0.05</td>
        <td>0.30</td>
        <td>1.11</td>
    </tr>
    <tr>
        <td>]13.0:∞[</td>
        <td>165,089</td>
        <td>0.17</td>
        <td>0.90</td>
        <td>3.59</td>
        <td>82,709</td>
        <td>0.04</td>
        <td>0.17</td>
        <td>0.75</td>
        <td>3,216</td>
        <td>0.02</td>
        <td>0.13</td>
        <td>0.66</td>
    </tr>
</table>

## 2022

### Desktop

<table>
    <tr>
        <th rowspan=2></th>
        <th colspan=4>JPEG</th>
        <th colspan=4>WebP</th>
        <th colspan=4>AVIF</th>
    </tr>
    <tr>
        <th rowspan=2>Sample size</th>
        <th colspan=3>bpp at percentile</th>
        <th rowspan=2>Sample size</th>
        <th colspan=3>bpp at percentile</th>
        <th rowspan=2>Sample size</th>
        <th colspan=3>bpp at percentile</th>
    </tr>
    <tr>
        <th>Megapixels</th>
        <th>10th</th>
        <th>50th</th>
        <th>90th</th>
        <th>10th</th>
        <th>50th</th>
        <th>90th</th>
        <th>10th</th>
        <th>50th</th>
        <th>90th</th>
    </tr>
    <tr>
        <td>]0.0:0.1]</td>
        <td>13,736,125</td>
        <td>0.99</td>
        <td>2.90</td>
        <td>10.76</td>
        <td>9,944,002</td>
        <td>0.52</td>
        <td>1.84</td>
        <td>6.68</td>
        <td>193,124</td>
        <td>0.54</td>
        <td>1.68</td>
        <td>5.72</td>
    </tr>
    <tr>
        <td>]0.1:0.2]</td>
        <td>3,188,089</td>
        <td>0.77</td>
        <td>2.04</td>
        <td>6.23</td>
        <td>2,136,409</td>
        <td>0.27</td>
        <td>1.03</td>
        <td>3.08</td>
        <td>50,268</td>
        <td>0.30</td>
        <td>0.80</td>
        <td>1.82</td>
    </tr>
    <tr>
        <td>]0.2:0.3]</td>
        <td>1,954,039</td>
        <td>0.64</td>
        <td>1.94</td>
        <td>6.10</td>
        <td>1,352,647</td>
        <td>0.26</td>
        <td>0.90</td>
        <td>2.76</td>
        <td>39,528</td>
        <td>0.26</td>
        <td>0.68</td>
        <td>1.59</td>
    </tr>
    <tr>
        <td>]0.3:0.4]</td>
        <td>1,247,211</td>
        <td>0.65</td>
        <td>1.90</td>
        <td>5.89</td>
        <td>810,128</td>
        <td>0.26</td>
        <td>0.87</td>
        <td>2.61</td>
        <td>20,272</td>
        <td>0.22</td>
        <td>0.68</td>
        <td>1.70</td>
    </tr>
    <tr>
        <td>]0.4:0.5]</td>
        <td>864,453</td>
        <td>0.65</td>
        <td>1.85</td>
        <td>5.72</td>
        <td>479,032</td>
        <td>0.27</td>
        <td>0.89</td>
        <td>2.60</td>
        <td>11,949</td>
        <td>0.20</td>
        <td>0.62</td>
        <td>1.51</td>
    </tr>
    <tr>
        <td>]0.5:0.6]</td>
        <td>533,730</td>
        <td>0.60</td>
        <td>1.75</td>
        <td>5.54</td>
        <td>324,648</td>
        <td>0.24</td>
        <td>0.84</td>
        <td>2.67</td>
        <td>7,328</td>
        <td>0.17</td>
        <td>0.54</td>
        <td>1.40</td>
    </tr>
    <tr>
        <td>]0.6:0.7]</td>
        <td>542,256</td>
        <td>0.55</td>
        <td>1.57</td>
        <td>5.06</td>
        <td>319,913</td>
        <td>0.23</td>
        <td>0.77</td>
        <td>2.36</td>
        <td>7,814</td>
        <td>0.19</td>
        <td>0.60</td>
        <td>1.50</td>
    </tr>
    <tr>
        <td>]0.7:0.8]</td>
        <td>359,223</td>
        <td>0.54</td>
        <td>1.58</td>
        <td>5.06</td>
        <td>215,650</td>
        <td>0.24</td>
        <td>0.82</td>
        <td>2.64</td>
        <td>5,220</td>
        <td>0.15</td>
        <td>0.52</td>
        <td>1.35</td>
    </tr>
    <tr>
        <td>]0.8:0.9]</td>
        <td>256,110</td>
        <td>0.50</td>
        <td>1.56</td>
        <td>4.83</td>
        <td>166,913</td>
        <td>0.21</td>
        <td>0.74</td>
        <td>2.29</td>
        <td>4,713</td>
        <td>0.19</td>
        <td>0.55</td>
        <td>1.45</td>
    </tr>
    <tr>
        <td>]0.9:1.0]</td>
        <td>281,235</td>
        <td>0.46</td>
        <td>1.47</td>
        <td>4.81</td>
        <td>173,384</td>
        <td>0.20</td>
        <td>0.70</td>
        <td>2.13</td>
        <td>8,461</td>
        <td>0.17</td>
        <td>0.48</td>
        <td>1.29</td>
    </tr>
    <tr>
        <td>]1.0:2.0]</td>
        <td>1,173,734</td>
        <td>0.43</td>
        <td>1.36</td>
        <td>4.36</td>
        <td>882,208</td>
        <td>0.17</td>
        <td>0.64</td>
        <td>1.97</td>
        <td>20,813</td>
        <td>0.11</td>
        <td>0.43</td>
        <td>1.24</td>
    </tr>
    <tr>
        <td>]2.0:3.0]</td>
        <td>359,929</td>
        <td>0.32</td>
        <td>1.14</td>
        <td>3.74</td>
        <td>294,927</td>
        <td>0.13</td>
        <td>0.56</td>
        <td>1.80</td>
        <td>10,644</td>
        <td>0.07</td>
        <td>0.32</td>
        <td>1.01</td>
    </tr>
    <tr>
        <td>]3.0:4.0]</td>
        <td>98,776</td>
        <td>0.29</td>
        <td>1.06</td>
        <td>3.40</td>
        <td>87,080</td>
        <td>0.05</td>
        <td>0.38</td>
        <td>1.47</td>
        <td>2,852</td>
        <td>0.02</td>
        <td>0.20</td>
        <td>0.81</td>
    </tr>
    <tr>
        <td>]4.0:5.0]</td>
        <td>79,505</td>
        <td>0.30</td>
        <td>1.03</td>
        <td>2.93</td>
        <td>56,047</td>
        <td>0.07</td>
        <td>0.35</td>
        <td>1.35</td>
        <td>1,607</td>
        <td>0.05</td>
        <td>0.28</td>
        <td>0.90</td>
    </tr>
    <tr>
        <td>]5.0:6.0]</td>
        <td>28,773</td>
        <td>0.26</td>
        <td>1.03</td>
        <td>3.40</td>
        <td>20,810</td>
        <td>0.06</td>
        <td>0.36</td>
        <td>1.44</td>
        <td>569</td>
        <td>0.05</td>
        <td>0.27</td>
        <td>0.89</td>
    </tr>
    <tr>
        <td>]6.0:7.0]</td>
        <td>24,419</td>
        <td>0.25</td>
        <td>0.96</td>
        <td>3.34</td>
        <td>12,525</td>
        <td>0.07</td>
        <td>0.32</td>
        <td>1.32</td>
        <td>572</td>
        <td>0.02</td>
        <td>0.18</td>
        <td>0.78</td>
    </tr>
    <tr>
        <td>]7.0:8.0]</td>
        <td>16,062</td>
        <td>0.30</td>
        <td>1.19</td>
        <td>3.44</td>
        <td>5,731</td>
        <td>0.06</td>
        <td>0.33</td>
        <td>1.24</td>
        <td>213</td>
        <td>0.04</td>
        <td>0.26</td>
        <td>0.92</td>
    </tr>
    <tr>
        <td>]8.0:9.0]</td>
        <td>21,439</td>
        <td>0.27</td>
        <td>0.98</td>
        <td>3.37</td>
        <td>5,647</td>
        <td>0.05</td>
        <td>0.29</td>
        <td>1.28</td>
        <td>209</td>
        <td>0.03</td>
        <td>0.19</td>
        <td>0.83</td>
    </tr>
    <tr>
        <td>]9.0:10.0]</td>
        <td>14,684</td>
        <td>0.28</td>
        <td>0.93</td>
        <td>3.40</td>
        <td>5,732</td>
        <td>0.06</td>
        <td>0.30</td>
        <td>1.21</td>
        <td>199</td>
        <td>0.04</td>
        <td>0.18</td>
        <td>0.75</td>
    </tr>
    <tr>
        <td>]10.0:11.0]</td>
        <td>7,909</td>
        <td>0.28</td>
        <td>1.16</td>
        <td>3.80</td>
        <td>3,128</td>
        <td>0.06</td>
        <td>0.31</td>
        <td>1.20</td>
        <td>64</td>
        <td>0.03</td>
        <td>0.21</td>
        <td>0.89</td>
    </tr>
    <tr>
        <td>]11.0:12.0]</td>
        <td>7,027</td>
        <td>0.16</td>
        <td>0.95</td>
        <td>3.26</td>
        <td>2,764</td>
        <td>0.06</td>
        <td>0.35</td>
        <td>1.27</td>
        <td>47</td>
        <td>0.04</td>
        <td>0.20</td>
        <td>0.68</td>
    </tr>
    <tr>
        <td>]12.0:13.0]</td>
        <td>16,135</td>
        <td>0.34</td>
        <td>1.43</td>
        <td>3.31</td>
        <td>3,702</td>
        <td>0.09</td>
        <td>0.49</td>
        <td>1.57</td>
        <td>171</td>
        <td>0.06</td>
        <td>0.32</td>
        <td>0.70</td>
    </tr>
    <tr>
        <td>]13.0:∞[</td>
        <td>55,662</td>
        <td>0.20</td>
        <td>0.85</td>
        <td>3.24</td>
        <td>14,799</td>
        <td>0.03</td>
        <td>0.23</td>
        <td>1.06</td>
        <td>357</td>
        <td>0.02</td>
        <td>0.12</td>
        <td>0.65</td>
    </tr>
</table>

### Mobile

<table>
    <tr>
        <th rowspan=2></th>
        <th colspan=4>JPEG</th>
        <th colspan=4>WebP</th>
        <th colspan=4>AVIF</th>
    </tr>
    <tr>
        <th rowspan=2>Sample size</th>
        <th colspan=3>bpp at percentile</th>
        <th rowspan=2>Sample size</th>
        <th colspan=3>bpp at percentile</th>
        <th rowspan=2>Sample size</th>
        <th colspan=3>bpp at percentile</th>
    </tr>
    <tr>
        <th>Megapixels</th>
        <th>10th</th>
        <th>50th</th>
        <th>90th</th>
        <th>10th</th>
        <th>50th</th>
        <th>90th</th>
        <th>10th</th>
        <th>50th</th>
        <th>90th</th>
    </tr>
    <tr>
        <td>]0.0:0.1]</td>
        <td>17,243,306</td>
        <td>0.72</td>
        <td>2.80</td>
        <td>10.39</td>
        <td>12,111,150</td>
        <td>0.54</td>
        <td>2.10</td>
        <td>9.72</td>
        <td>186,531</td>
        <td>0.49</td>
        <td>1.54</td>
        <td>5.21</td>
    </tr>
    <tr>
        <td>]0.1:0.2]</td>
        <td>4,262,640</td>
        <td>0.73</td>
        <td>2.00</td>
        <td>6.21</td>
        <td>2,579,674</td>
        <td>0.22</td>
        <td>1.11</td>
        <td>5.69</td>
        <td>61,001</td>
        <td>0.32</td>
        <td>0.88</td>
        <td>2.72</td>
    </tr>
    <tr>
        <td>]0.2:0.3]</td>
        <td>2,756,504</td>
        <td>0.63</td>
        <td>1.88</td>
        <td>5.97</td>
        <td>1,686,229</td>
        <td>0.26</td>
        <td>0.91</td>
        <td>3.06</td>
        <td>41,968</td>
        <td>0.24</td>
        <td>0.68</td>
        <td>1.61</td>
    </tr>
    <tr>
        <td>]0.3:0.4]</td>
        <td>1,806,607</td>
        <td>0.63</td>
        <td>1.83</td>
        <td>5.79</td>
        <td>947,242</td>
        <td>0.25</td>
        <td>0.85</td>
        <td>2.98</td>
        <td>21,942</td>
        <td>0.20</td>
        <td>0.66</td>
        <td>1.64</td>
    </tr>
    <tr>
        <td>]0.4:0.5]</td>
        <td>1,268,956</td>
        <td>0.66</td>
        <td>1.80</td>
        <td>5.63</td>
        <td>569,657</td>
        <td>0.27</td>
        <td>0.87</td>
        <td>2.89</td>
        <td>14,951</td>
        <td>0.20</td>
        <td>0.62</td>
        <td>1.53</td>
    </tr>
    <tr>
        <td>]0.5:0.6]</td>
        <td>807,713</td>
        <td>0.61</td>
        <td>1.68</td>
        <td>5.36</td>
        <td>438,206</td>
        <td>0.24</td>
        <td>0.81</td>
        <td>3.01</td>
        <td>10,164</td>
        <td>0.19</td>
        <td>0.59</td>
        <td>1.48</td>
    </tr>
    <tr>
        <td>]0.6:0.7]</td>
        <td>865,898</td>
        <td>0.55</td>
        <td>1.51</td>
        <td>4.82</td>
        <td>449,990</td>
        <td>0.22</td>
        <td>0.76</td>
        <td>2.54</td>
        <td>10,060</td>
        <td>0.16</td>
        <td>0.53</td>
        <td>1.34</td>
    </tr>
    <tr>
        <td>]0.7:0.8]</td>
        <td>543,887</td>
        <td>0.57</td>
        <td>1.56</td>
        <td>4.77</td>
        <td>260,834</td>
        <td>0.26</td>
        <td>0.86</td>
        <td>2.94</td>
        <td>7,060</td>
        <td>0.16</td>
        <td>0.51</td>
        <td>1.32</td>
    </tr>
    <tr>
        <td>]0.8:0.9]</td>
        <td>354,518</td>
        <td>0.51</td>
        <td>1.54</td>
        <td>4.73</td>
        <td>178,546</td>
        <td>0.22</td>
        <td>0.73</td>
        <td>2.45</td>
        <td>6,863</td>
        <td>0.16</td>
        <td>0.56</td>
        <td>1.33</td>
    </tr>
    <tr>
        <td>]0.9:1.0]</td>
        <td>382,035</td>
        <td>0.49</td>
        <td>1.45</td>
        <td>4.69</td>
        <td>170,415</td>
        <td>0.20</td>
        <td>0.69</td>
        <td>2.27</td>
        <td>7,481</td>
        <td>0.17</td>
        <td>0.46</td>
        <td>1.11</td>
    </tr>
    <tr>
        <td>]1.0:2.0]</td>
        <td>1,553,290</td>
        <td>0.44</td>
        <td>1.33</td>
        <td>4.26</td>
        <td>759,601</td>
        <td>0.16</td>
        <td>0.59</td>
        <td>2.00</td>
        <td>18,573</td>
        <td>0.11</td>
        <td>0.39</td>
        <td>1.11</td>
    </tr>
    <tr>
        <td>]2.0:3.0]</td>
        <td>427,932</td>
        <td>0.36</td>
        <td>1.16</td>
        <td>3.82</td>
        <td>165,163</td>
        <td>0.13</td>
        <td>0.52</td>
        <td>1.84</td>
        <td>6,137</td>
        <td>0.08</td>
        <td>0.28</td>
        <td>0.86</td>
    </tr>
    <tr>
        <td>]3.0:4.0]</td>
        <td>124,976</td>
        <td>0.34</td>
        <td>1.10</td>
        <td>3.42</td>
        <td>48,351</td>
        <td>0.11</td>
        <td>0.44</td>
        <td>1.56</td>
        <td>2,048</td>
        <td>0.02</td>
        <td>0.14</td>
        <td>0.68</td>
    </tr>
    <tr>
        <td>]4.0:5.0]</td>
        <td>101,880</td>
        <td>0.30</td>
        <td>1.03</td>
        <td>2.87</td>
        <td>47,768</td>
        <td>0.08</td>
        <td>0.33</td>
        <td>1.19</td>
        <td>942</td>
        <td>0.05</td>
        <td>0.17</td>
        <td>0.77</td>
    </tr>
    <tr>
        <td>]5.0:6.0]</td>
        <td>36,761</td>
        <td>0.30</td>
        <td>1.10</td>
        <td>3.44</td>
        <td>14,382</td>
        <td>0.07</td>
        <td>0.35</td>
        <td>1.32</td>
        <td>417</td>
        <td>0.05</td>
        <td>0.21</td>
        <td>0.76</td>
    </tr>
    <tr>
        <td>]6.0:7.0]</td>
        <td>32,541</td>
        <td>0.27</td>
        <td>0.97</td>
        <td>3.34</td>
        <td>12,732</td>
        <td>0.07</td>
        <td>0.35</td>
        <td>1.38</td>
        <td>311</td>
        <td>0.02</td>
        <td>0.10</td>
        <td>0.54</td>
    </tr>
    <tr>
        <td>]7.0:8.0]</td>
        <td>22,436</td>
        <td>0.33</td>
        <td>1.27</td>
        <td>3.51</td>
        <td>5,780</td>
        <td>0.07</td>
        <td>0.35</td>
        <td>1.28</td>
        <td>131</td>
        <td>0.04</td>
        <td>0.24</td>
        <td>0.76</td>
    </tr>
    <tr>
        <td>]8.0:9.0]</td>
        <td>29,219</td>
        <td>0.28</td>
        <td>0.97</td>
        <td>3.30</td>
        <td>6,014</td>
        <td>0.06</td>
        <td>0.29</td>
        <td>1.32</td>
        <td>229</td>
        <td>0.03</td>
        <td>0.16</td>
        <td>0.74</td>
    </tr>
    <tr>
        <td>]9.0:10.0]</td>
        <td>20,686</td>
        <td>0.29</td>
        <td>1.03</td>
        <td>3.47</td>
        <td>6,305</td>
        <td>0.07</td>
        <td>0.34</td>
        <td>1.35</td>
        <td>136</td>
        <td>0.06</td>
        <td>0.21</td>
        <td>1.22</td>
    </tr>
    <tr>
        <td>]10.0:11.0]</td>
        <td>11,455</td>
        <td>0.29</td>
        <td>1.19</td>
        <td>3.90</td>
        <td>3,587</td>
        <td>0.08</td>
        <td>0.31</td>
        <td>1.17</td>
        <td>89</td>
        <td>0.03</td>
        <td>0.13</td>
        <td>0.83</td>
    </tr>
    <tr>
        <td>]11.0:12.0]</td>
        <td>9,722</td>
        <td>0.23</td>
        <td>0.95</td>
        <td>3.21</td>
        <td>3,204</td>
        <td>0.07</td>
        <td>0.37</td>
        <td>1.32</td>
        <td>74</td>
        <td>0.05</td>
        <td>0.18</td>
        <td>0.53</td>
    </tr>
    <tr>
        <td>]12.0:13.0]</td>
        <td>24,753</td>
        <td>0.32</td>
        <td>1.43</td>
        <td>3.31</td>
        <td>4,801</td>
        <td>0.10</td>
        <td>0.52</td>
        <td>1.58</td>
        <td>144</td>
        <td>0.02</td>
        <td>0.27</td>
        <td>0.74</td>
    </tr>
    <tr>
        <td>]13.0:∞[</td>
        <td>76,439</td>
        <td>0.21</td>
        <td>0.89</td>
        <td>3.32</td>
        <td>16,375</td>
        <td>0.04</td>
        <td>0.25</td>
        <td>1.04</td>
        <td>431</td>
        <td>0.02</td>
        <td>0.14</td>
        <td>0.71</td>
    </tr>
</table>

# How to reproduce these results

Please follow the instructions here:  
[https://github.com/HTTPArchive/httparchive.org/blob/main/docs/gettingstarted\_bigquery.md](https://github.com/HTTPArchive/httparchive.org/blob/main/docs/gettingstarted_bigquery.md)  

<details>
  <summary>Example query</summary>

```sql
#standardSQL
# Measuring img loaded bytes and dimensions, broken down by detected format and megapixel range

CREATE TEMPORARY FUNCTION getSrcsetInfo(responsiveImagesJsonString STRING)
RETURNS ARRAY<STRUCT<imgURL STRING, approximateResourceWidth INT64, approximateResourceHeight INT64, byteSize INT64, bitsPerPixel NUMERIC, isPixel BOOL, isDataURL BOOL, resourceFormat STRING>>
LANGUAGE js AS '''

function pithyType( { contentType, url } ) {
  const subtypeMap = {
      'jpg': 'jpg',
      'png': 'png',
      'gif': 'gif',
      'webp': 'webp',
      'avif': 'avif'
  };

  function normalizeSubtype( subtype ) {
      if ( subtypeMap[ subtype ] ) {
          return subtypeMap[ subtype ];
      }
      return 'unknown'; // switch between:
                        // `subtype`
                        //     to see everything, check if there's anything else worth capturing
                        // `'unknown'`
                        //     to make results manageable
  }

  // if it's a data url, take the mime type from there, done.
  if ( url && typeof url === "string" ) {
      const match = url.toLowerCase().match( /^data:image\\/([\\w\\-\\.\\+]+)/ );
      if ( match && match[ 1 ] ) {
          return normalizeSubtype( match[ 1 ] );
      }
  }

  // if we get a content-type header, use it!
  if ( contentType && typeof contentType === "string" ) {
      const match = contentType.toLowerCase().match( /image\\/([\\w\\-\\.\\+]+)/ );
      if ( match && match[ 1 ] ) {
          return normalizeSubtype( match[ 1 ] );
      }
  }

  // otherwise fall back to extension in the URL
  if ( url && typeof url === "string" ) {
      const splitOnSlashes = url.split("/");
      if ( splitOnSlashes.length > 1 ) {
          const afterLastSlash = splitOnSlashes[ splitOnSlashes.length - 1 ],
                splitOnDots = afterLastSlash.split(".");
          if ( splitOnDots.length > 1 ) {
              return normalizeSubtype(
                  splitOnDots[ splitOnDots.length - 1 ]
                    .toLowerCase()
                    .replace( /^(\\w+)[\\?\\&\\#].*/, '$1' ) // strip query params
              );
          }
      }
  }

  // otherwise throw up our hands
  return 'unknown';
  }

  const parsed = JSON.parse( responsiveImagesJsonString );
  if ( parsed && parsed.map ) {
    const dataRegEx = new RegExp('^data');
    return parsed.map( d => ({
      imgURL: d.url,
      approximateResourceWidth: Math.floor( d.approximateResourceWidth || 0 ),
      approximateResourceHeight: Math.floor( d.approximateResourceHeight || 0 ),
      byteSize: Math.floor( d.byteSize || 0 ),
      bitsPerPixel: parseFloat( d.bitsPerPixel || 0 ),
      isPixel: d.approximateResourceWidth == 1 && d.approximateResourceHeight == 1,
      isDataURL: dataRegEx.test(d.url),
      resourceFormat: pithyType({ contentType: d.mimeType, url: d.url })
    }) );
  }
''';

WITH imgs AS (
  SELECT
    _TABLE_SUFFIX AS client,
    url AS pageURL,
    imgURL,
    approximateResourceWidth,
    approximateResourceHeight,
    byteSize,
    bitsPerPixel,
    isPixel,
    isDataURL,
    (approximateResourceWidth * approximateResourceHeight) / 1000000 AS megapixels,
    (approximateResourceWidth / approximateResourceHeight) AS aspectRatio,
    resourceFormat
  FROM
    `httparchive.pages.2024_06_01_*`,
    UNNEST(getSrcsetInfo(JSON_QUERY(JSON_VALUE(payload, '$._responsive_images'), '$.responsive-images')))
),

imgs_with_histogram_bucket AS (
  SELECT
    *,
    CASE
      WHEN megapixels >= 0  AND megapixels < 0.1 THEN '0.0-0.1MP'
      WHEN megapixels >= 0.1  AND megapixels < 0.2 THEN '0.1-0.2MP'
      WHEN megapixels >= 0.2  AND megapixels < 0.3 THEN '0.2-0.3MP'
      WHEN megapixels >= 0.3  AND megapixels < 0.4 THEN '0.3-0.4MP'
      WHEN megapixels >= 0.4  AND megapixels < 0.5 THEN '0.4-0.5MP'
      WHEN megapixels >= 0.5  AND megapixels < 0.6 THEN '0.5-0.6MP'
      WHEN megapixels >= 0.6  AND megapixels < 0.7 THEN '0.6-0.7MP'
      WHEN megapixels >= 0.7  AND megapixels < 0.8 THEN '0.7-0.8MP'
      WHEN megapixels >= 0.8  AND megapixels < 0.9 THEN '0.8-0.9MP'
      WHEN megapixels >= 0.9  AND megapixels < 1.0 THEN '0.9-1.0MP'
      WHEN megapixels >= 1.0  AND megapixels < 2.0 THEN '1.0-2.0MP'
      WHEN megapixels >= 2.0  AND megapixels < 3.0 THEN '2.0-3.0MP'
      WHEN megapixels >= 3.0  AND megapixels < 4.0 THEN '3.0-4.0MP'
      WHEN megapixels >= 4.0  AND megapixels < 5.0 THEN '4.0-5.0MP'
      WHEN megapixels >= 5.0  AND megapixels < 6.0 THEN '5.0-6.0MP'
      WHEN megapixels >= 6.0  AND megapixels < 7.0 THEN '6.0-7.0MP'
      WHEN megapixels >= 7.0  AND megapixels < 8.0 THEN '7.0-8.0MP'
      WHEN megapixels >= 8.0  AND megapixels < 9.0 THEN '8.0-9.0MP'
      WHEN megapixels >= 9.0  AND megapixels < 10.0 THEN '9.0-10.0MP'
      WHEN megapixels >= 10.0  AND megapixels < 11.0 THEN '10.0-11.0MP'
      WHEN megapixels >= 11.0  AND megapixels < 12.0 THEN '11.0-12.0MP'
      WHEN megapixels >= 12.0  AND megapixels < 13.0 THEN '12.0-13.0MP'
      WHEN megapixels >= 13 THEN '13+MP'
      ELSE 'Other'  -- Handles cases where megapixels might be NULL or negative (shouldn't happen, but good to be safe)
    END AS megapixel_bucket
  FROM
    imgs
  WHERE
    approximateResourceWidth > 1 AND approximateResourceHeight > 1  -- Exclude 1x1 pixel images
),


percentiles AS (
  SELECT
    client,
    resourceFormat,
    megapixel_bucket,
    APPROX_QUANTILES(approximateResourceWidth, 1000) AS resourceWidthPercentiles,
    APPROX_QUANTILES(approximateResourceHeight, 1000) AS resourceHeightPercentiles,
    APPROX_QUANTILES(aspectRatio, 1000) AS aspectRatioPercentiles,
    APPROX_QUANTILES(megapixels, 1000) AS megapixelsPercentiles,
    APPROX_QUANTILES(byteSize, 1000) AS byteSizePercentiles,
    APPROX_QUANTILES(bitsPerPixel, 1000) AS bitsPerPixelPercentiles,
    COUNT(0) AS imgCount
  FROM
    imgs_with_histogram_bucket
  GROUP BY
    client,
    resourceFormat,
    megapixel_bucket
)

SELECT
  percentile,
  client,
  resourceFormat,
  megapixel_bucket,
  imgCount,
  resourceWidthPercentiles[OFFSET(percentile * 10)] AS resourceWidth,
  resourceHeightPercentiles[OFFSET(percentile * 10)] AS resourceHeight,
  aspectRatioPercentiles[OFFSET(percentile * 10)] AS aspectRatio,
  megapixelsPercentiles[OFFSET(percentile * 10)] AS megapixels,
  byteSizePercentiles[OFFSET(percentile * 10)] AS byteSize,
  bitsPerPixelPercentiles[OFFSET(percentile * 10)] AS bitsPerPixel
FROM
  percentiles,
  UNNEST([0, 10, 25, 50, 75, 90, 100]) AS percentile
ORDER BY
  megapixel_bucket,
  imgCount DESC,
  percentile;
```

</details>

# Acknowledgments

Many thanks to [Philip Jägenstedt](https://github.com/foolip) for gathering the data, and to the people behind the Web Almanac effort for their appreciated hard work and for [considering the filters above](https://github.com/HTTPArchive/almanac.httparchive.org/issues/3596#issuecomment-2285473857).  
Thank you [Frank Galligan](https://github.com/FrankGalligan) for fetching 2022 and 2024 data.