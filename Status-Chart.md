[https://jsfiddle.net/sk0d7mym/1/](https://jsfiddle.net/sk0d7mym/1/)

```
<table class="table table-hover table-bordered table-responsive" style="width:500px">
  <thead>
    <tr >
      <th class="text-center">Projects</th>
      <th class="text-center">Status 1</th>
      <th class="text-center">Status 2</th>
      <th class="text-center">Status 3</th>
      <th class="text-center">Status 4</th>
      <th class="text-center">Status 5</th>
    </tr>
  </thead>
  <tbody>

  </tbody>
</table>
```

```
var data = [{
  name: "Project 1",
  status: "4"
}, {
  name: "Project 2",
  status: "5"
}, {
  name: "Project 3",
  status: "3"
}, {
  name: "Project 4",
  status: "2"
}, {
  name: "Project 5",
  status: "5"
}, {
  name: "Project 6",
  status: "2"
}]

var table = $('.table');

$.each(data, function(index, value) {
  var projectID = value.name.replace(/ +/g, "");
  table.find('tbody:last')
    .append($("<tr id=" + projectID + ">")
      .append($('<td>')
        .text(value.name)
      )
    )

  var projectRow = $('#' + projectID);

  for (var i = 0; i < value.status; i++) {
    projectRow.append($('<td class="success">'));
  }

})

```