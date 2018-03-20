<table>
  <thead>
    <tr>
      <th>Week Starting</th>
      <th>Traiger</th>
    </tr>
  </thead>
  <tbody id="triageList"></tbody>
</table>

<script type="text/javascript">
  var pad = function(n, size) {
    var s = String(n);
    while (s.length < (size || 2)) {s = "0" + s;}

    return s;
  }

  var milestones = [
  {
    'week': '2018-01-02',
    'name': 'Sam'
  },
  {
    'week': '2018-01-09',
    'name': 'Steve'
  },
  {
    'week': '2018-01-16',
    'name': 'Jaspar'
  },
  {
    'week': '2018-01-23',
    'name': 'Will'
  },
  {
    'week': '2018-01-30',
    'name': 'Alasdair'
  },
  {
    'week': '2018-02-06',
    'name': 'James'
  },
  {
    'week': '2018-02-13',
    'name': 'Dan'
  },
  {
    'week': '2018-02-20',
    'name': 'Sam'
  },
  {
    'week': '2018-02-27',
    'name': 'Rob'
  },
  {
    'week': '2018-03-06',
    'name': 'Steve'
  },
  {
    'week': '2018-03-13',
    'name': 'Jaspar'
  },
  {
    'week': '2018-03-20',
    'name': 'Will'
  },
  {
    'week': '2018-03-27',
    'name': 'Alasdair'
  },
  {
    'week': '2018-04-03',
    'name': 'James'
  },
  {
    'week': '2018-04-10',
    'name': 'Dan'
  },
  {
    'week': '2018-04-17',
    'name': 'Sam'
  },
  {
    'week': '2018-04-24',
    'name': 'Rob'
  },
  {
    'week': '2018-05-01',
    'name': 'Steve'
  },
  {
    'week': '2018-05-08',
    'name': 'Jaspar'
  },
  {
    'week': '2018-05-15',
    'name': 'Will'
  },
  {
    'week': '2018-05-22',
    'name': 'Alasdair'
  },
  {
    'week': '2018-05-29',
    'name': 'James'
  },
  {
    'week': '2018-06-05',
    'name': 'Dan'
  },
  {
    'week': '2018-06-12',
    'name': 'Sam'
  },
  {
    'week': '2018-06-19',
    'name': 'Rob'
  },
  {
    'week': '2018-06-26',
    'name': 'Steve'
  },
  {
    'week': '2018-07-03',
    'name': 'Jaspar'
  },
  {
    'week': '2018-07-10',
    'name': 'Will'
  },
  {
    'week': '2018-07-17',
    'name': 'Alasdair'
  },
  {
    'week': '2018-07-24',
    'name': 'James'
  },
  {
    'week': '2018-07-31',
    'name': 'Dan'
  },
  {
    'week': '2018-08-07',
    'name': 'Sam'
  },
  {
    'week': '2018-08-14',
    'name': 'Rob'
  },
  {
    'week': '2018-08-21',
    'name': 'Steve'
  },
  {
    'week': '2018-08-28',
    'name': 'Jaspar'
  },
  {
    'week': '2018-09-04',
    'name': 'Will'
  },
  {
    'week': '2018-09-11',
    'name': 'Alasdair'
  },
  {
    'week': '2018-09-18',
    'name': 'James'
  },
  {
    'week': '2018-09-25',
    'name': 'Dan'
  },
  {
    'week': '2018-10-02',
    'name': 'Sam'
  },
  {
    'week': '2018-10-09',
    'name': 'Rob'
  },
  {
    'week': '2018-10-16',
    'name': 'Steve'
  },
  {
    'week': '2018-10-23',
    'name': 'Jaspar'
  },
  {
    'week': '2018-10-30',
    'name': 'Will'
  },
  {
    'week': '2018-11-06',
    'name': 'Alasdair'
  },
  {
    'week': '2018-11-13',
    'name': 'James'
  },
  {
    'week': '2018-11-20',
    'name': 'Dan'
  },
  {
    'week': '2018-11-27',
    'name': 'Sam'
  },
  {
    'week': '2018-12-04',
    'name': 'Rob'
  },
  {
    'week': '2018-12-11',
    'name': 'Steve'
  },
  {
    'week': '2018-12-18',
    'name': 'Jaspar'
  },
  {
    'week': '2018-12-25',
    'name': 'Will'
  },
  {
    'week': '2019-01-01',
    'name': 'Alasdair'
  }
];

  var triageList = document.getElementById('triageList');

  var dateObj = new Date();
  dateObj.setDate(dateObj.getDate()-10);

  var month = dateObj.getUTCMonth() + 1; //months from 1-12
  month = pad(month);

  var day = dateObj.getUTCDate();
  day = pad(day);

  var year = dateObj.getUTCFullYear();

  var cutoffDate = year + "-" + month + "-" + day;

  for(var i=0; i < milestones.length; i++) {
    if(milestones[i].week > cutoffDate){
      var row = document.createElement('tr');

      var weekCell = document.createElement('td');
      weekCell.innerText = milestones[i].week;

      var triagerCell = document.createElement('td');
      triagerCell.innerText = milestones[i].name;

      row.appendChild(weekCell);
      row.appendChild(triagerCell);

      triageList.appendChild(row);
    }
  }
</script>
