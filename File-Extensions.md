<table>
	<tr>
		<th>Extension</th>
		<th>Process order</th>
	</tr>
	<tr>
		<td>x</td>
		<td>will be processed by Logos, then preprocessed and compiled as objective-c.</td>
	</tr>
	<tr>
		<td>xm</td>
		<td>will be processed by Logos, then preprocessed and compiled as objective-c++.</td>
	</tr>
	<tr>
		<td>xi</td>
		<td>will be preprocessed as objective-c first, then Logos will process the result, and then it will be compiled.</td>
	</tr>
	<tr>
		<td>xmi</td>
		<td>will be preprocessed as objective-c++ first, then Logos will process the result, and then it will be compiled.</td>
	</tr>
</table>

xi or xmi files can use Logos directives in #define macros.