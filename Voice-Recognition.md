# Voice Recognition

Voice recognition sends the voice data captured by the microphone to the KT AI server, and the server processes the voice recognition and delivers the result. The Voice recognition stream is delivered to the KT AI server using a protocol called GRPC and is provided by the call function in the “aimakerskitutil” module. A detailed description of the GRPC API can be found in (ㅇㅇ). An example is “ex2_stttest.js” and is described below. The following example uses AI.Makers.Kit Voice recognition.

```
    const record=require('node-record-lpcm16');
    const aikit=require('./aimakerskitutil'); // ---> (1)

    //---> (2)
    const client_id='';
    const client_key='';
    const client_secret='';
    const json_path='';

    const cert_path='../data/ca-bundle.pem';
    const proto_path='../data/gigagenieRPC.proto';
    //---> (2)

    function initMic(){/ / ---> (3)
            return record.start({
                    sampleRateHertz: 16000,
                    threshold: 0,
                    verbose: false,
                    recordProgram: 'arecord',
                    silence: '10.0',
            })
    };
    let writeFlag=0;

    //aikit.initialize(client_id,client_key,client_secret,cert_path,proto_path); // ---> (4)
    aikit.initializeJson(json_path,cert_path,proto_path); // ---> (4)
    const ktstt=aikit.getVoice2Text();// ---> (5)
    ktstt.on('error',(error)=>{ // ---> (6)
        console.log('Error:'+error);
    });
    ktstt.on('data',(data)=>{ // ---> (7)
        console.log('data:'+JSON.stringify(data));
    });
    ktstt.on('end',()=>{ // ---> (8)
            console.log('pcm end');
            record.stop();
            writeFlag=0;
            ktstt.end();
    });
    ktstt.write({reqOptions:{mode:0,lang:0}}); // ---> (9)
    writeFlag=1;
    const mic=initMic();
    mic.on('data',(data)=>{ // ---> (10)
        if(writeFlag===1) ktstt.write({audioContent:data});
    });
    console.log('say something');
```

(1) This module provides GRPC call of AI.Makers.Kit. (2), set the “client key” issued from the Developer Center. Set the client_id/client_key/client_secret described in client.json directly or set the client.json file path to jsonpath. If you set the Client_id/client_key/client_secret directly, you should use aikit.initialize(client_id, client_key, client_secret, cert_path, proto_path) in (4) and use aikit.initializeJson (json_path, cert_path, proto_path) when setting json_path . (3) is a code for microphone capture, processed by 16000 sampling, and uses a recording program called arecord. Initialize the aimakerskitutil module with the value set in (4) to (2). (5), when a library call is made for voice recognition, an object capable of receiving voice data and receiving the result is transmitted. (6), data reception event (7), and end (8) events in (6), (7) and (8) (7) At the data reception event, the voice recognition result is transmitted. (9) to the KT AI server. Speech recognition starts when the setting value is passed. (10) When data is generated from the microphone, voice recognition data is input.