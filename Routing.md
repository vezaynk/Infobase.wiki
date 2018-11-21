Routing mechanism is slightly modified compared to standard MVC in a completely non-intrusive manner (We did it!).

# Problem Statement
Somewhere, someone has decided that URLs ought to be multilingual:

<table>
<tr>
<th>URL</th>
<th>:thumbsdown:/:thumbsup:</th>
</tr>
<tr>
<td>francais.ca/hello/world</td>
<td>:thumbsdown:</td>
</tr>
<tr>
<td>francais.ca/hello-salut/world-monde</td>
<td>:thumbsdown:</td>
</tr>
<tr>
<td>francais.ca/salut/monde</td>
<td>:thumbsup:</td>
</tr>
<tr>
<td>english.ca/hello/world</td>
<td>:thumbsup:</td>
</tr>
</table>

MVC does not support this use-case without a lot of redundancy in controller and actions.

# Constraints
Whatever the solution, it should neither break the anchor link helper tags (`<a asp-controller="hello" asp-action="world">`) nor break IIS virtual paths.

# Solution
The Infobase project takes a compromise by adding a language parameter to the urls: `/fr/salut/monde`. The parameter is then used to lookup the meaning of the other parameters in a [dictionary](https://github.com/knyzorg/Infobase/blob/master/Common/RouteLocalizer.cs#L14) and route to the correct action by [overriding the inputted parameters to the identified ones](https://github.com/knyzorg/Infobase/blob/master/TranslationRoute.cs#L38).

In order to preserve helper functionality, it is also [capable of returning virtual paths](https://github.com/knyzorg/Infobase/blob/master/TranslationRoute.cs#L23), essentially replacing the controller and action names with the localized version.

