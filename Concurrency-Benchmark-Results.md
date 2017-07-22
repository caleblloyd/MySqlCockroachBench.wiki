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
        <td>0.12</td>
        <td>0.56</td>
        <td>0.31</td>
        <td>2.77</td>
    </tr>
    <tr>
        <td>100x Insert</td>
        <td>1.16</td>
        <td>5.67</td>
        <td>2.41</td>
        <td>25.89</td>
    </tr>
    <tr>
        <td>10x Select</td>
        <td>0.04</td>
        <td>0.10</td>
        <td>1.04</td>
        <td>4.99</td>
    </tr>
    <tr>
        <td>100x Select</td>
        <td>1.42</td>
        <td>5.74</td>
        <td>107.79</td>
        <td></td>
    </tr>
    <tr>
        <td>10x Update</td>
        <td>0.11</td>
        <td>0.54</td>
        <td>0.29</td>
        <td>2.94</td>
    </tr>
    <tr>
        <td>100x Update</td>
        <td>1.10</td>
        <td>5.65</td>
        <td>2.25</td>
        <td></td>
    </tr>
</table>