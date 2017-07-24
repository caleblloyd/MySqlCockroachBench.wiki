<table>
    <tr>
        <th></th>
        <th colspan="2">10 Concurrent Connections</th>
        <th colspan="2">100 Concurrent Connections</th>
    </tr>
    <tr>
        <td></td>
        <td>MySql</td>
        <td>CockroachDB</td>
        <td>MySql</td>
        <td>CockroachDB</td>
    </tr>
    <tr>
        <td>10x Insert</td>
        <td>0.11</td>
        <td>0.57</td>
        <td>0.21</td>
        <td>2.68</td>
    </tr>
    <tr>
        <td>100x Insert</td>
        <td>1.15</td>
        <td>5.54</td>
        <td>2.14</td>
        <td>26.18</td>
    </tr>
    <tr>
        <td>10x Select</td>
        <td>0.05</td>
        <td>0.07</td>
        <td>0.88</td>
        <td>3.86</td>
    </tr>
    <tr>
        <td>100x Select</td>
        <td>2.30</td>
        <td>4.06</td>
        <td>84.86</td>
        <td>342.15</td>
    </tr>
    <tr>
        <td>10x Update</td>
        <td>0.10</td>
        <td>0.540</td>
        <td>0.25</td>
        <td>2.99</td>
    </tr>
    <tr>
        <td>100x Update</td>
        <td>1.14</td>
        <td>5.55</td>
        <td>2.13</td>
        <td>26.55</td>
    </tr>
</table>