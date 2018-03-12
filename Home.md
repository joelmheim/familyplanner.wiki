Welcome to the familyplanner wiki!


Forslag til datastruktur

    _getEvents() {
        //ToDo - replace with request to API
        const eventList = [
            {_id:'1',
              actor: {_id:'1', name: 'Emma', image:'./images/emma.jpeg' },
              helper: {_id:'2', name: 'Marita', image:'./images/marita.jpeg'},
              start: '2018-08-22T16:10:00.000Z',
              end: '2018-08-22T17:30:00.000Z',
              activity: {name: 'Fotballtrening', location: 'Ranheim'}
            },
            {_id:'2',
              actor: {_id:'3', name: 'Sondre', image:'./images/avatar2.jpeg' },
              start: '2018-08-23T16:10:00.000Z',
              end: '2018-08-23T17:30:00.000Z',
              activity: {name: 'Fotballtrening', location: 'Molde'}
            }];

         return eventList.map( (aevent)=>{
           return(<aEvent
                key={aevent.eid} actor='dummy'/>);
         });
     }