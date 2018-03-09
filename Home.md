Welcome to the familyplanner wiki!


Forslag til datastruktur

    `_getEvents() {`
        `//ToDo - replace with request to API`
        `const eventList = [`
            `{eid:'1',`
             `actor: {pid:1, name: 'Emma', avatarUrl:'./images/avatar1.jpeg' },`
             `helper: {pid:2, name: 'Marita',avatarUrl:'./images/avatar3.jpeg'},`
             `start: {type: Date, iso: '2018-08-22T18:10:00.000Z'},`
             `end: {type: Date, iso: '2018-08-22T19:30:00.000Z'},`
             `activity: {type: 'fotballtrening', location: 'Ranheim'}`
             `},`
            `{eid:'2',`
             `actor: {pid:3, name: 'Sondre', avatarUrl:'./images/avatar2.jpeg' },`
             `start: {type: Date, iso: '2018-08-23T18:10:00.000Z'},`
             `end: {type: Date, iso: '2018-08-23T19:30:00.000Z'},`
             `activity: {type: 'fotballtrening', location: 'Molde'}`
            `}];`

        `return eventList.map( (aevent)=>{`
            `return(<aEvent`
                `key={aevent.eid} actor='dummy'/>);`
        `});`
    `}`