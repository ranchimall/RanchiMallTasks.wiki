# Inserting missing transaction and missing block in Flosight

## Service Architecture
1. The whole product has service architecture. The services are started. They are listening, and then act when a match happens on network data.
2. The block stores the header data as well as transaction data. So we need to just store the full block data, and it will process the block and extract the transaction, and put it in its place. https://learnmeabitcoin.com/technical/blkdat

## From node_modules/flocore-node/test/services/db/index.unit.js  
```Javascript
describe('#get', function() {
    it('should get a value from the db', function(done) {
      var get = sandbox.stub().callsArgWith(2, null, 'data');
      dbService._store = { get: get };
      dbService.get('key', function(err, value) {
        if (err) {
          return done(err);
        }
        value.should.equal('data');
        done();
      });
    });
```
USE dbService._store = { get: get }; in PUT format

## From node_modules/flocore-node/test/services/db/index.unit.js 
```Javascript
describe('#_setVersion', function() {
    it('should set the version', function(done) {
      var put = sandbox.stub(dbService, 'put').callsArgWith(2, null);
      dbService._setVersion(function(err) {
        put.should.be.calledOnce;
        put.args[0][0].toString('hex').should.deep.equal('ffff76657273696f6e');
        put.args[0][1].toString('hex').should.deep.equal('00000001');
        done();
      });
    });
  });
```
## node_modules/flocore-node/test/services/transaction/index.unit.js
```Javascript
describe('#_getInputValues', function() {

    it('should get input values', function(done) {

      var put = sandbox.stub().callsArgWith(2, null);
      txService._db = { put: put };

      sandbox.stub(txService, '_getTransaction').callsArgWith(2, null, tx.txid(), tx, {});

      tx.__inputValues = [];

      txService._getInputValues(tx, {}, function(err, values) {

        if (err) {
          return done(err);
        }

        values.should.deep.equal([1139033, 1139033, 500000, 1139033]);
        done();

      });

    });
  });
```
## node_modules/flocore-node/test/services/db/index.unit.js

```Javascript
describe('#put', function() {
    it('should put a value in the db', function(done) {
      var put = sandbox.stub().callsArgWith(2, null);
      dbService._store = { put: put };
      dbService.put(new Buffer('key'), new Buffer('value'), function(err) {
        if (err) {
          return done(err);
        }
        put.should.be.calledOnce;
        done();
      });
    });

```

## node_modules/flocore-node/lib/services/db/index.js

```Javascript
DB.prototype._setDataPath = function() {
  assert(fs.existsSync(this.node.datadir), 'Node is expected to have a "datadir" property');
  if (this.node.network === 'livenet' || this.node.network === 'mainnet') {
    this.dataPath = this.node.datadir + '/flocorenode.db';
  } else if (this.node.network === 'regtest') {
      this.dataPath = this.node.datadir + '/regtest/flocorenode.db';
  } else if (this.node.network === 'testnet') {
      this.dataPath = this.node.datadir + '/testnet/flocorenode.db';
  } else {
    throw new Error('Unknown network: ' + this.network);
  }
};

DB.prototype.start = function(callback) {

  if (!fs.existsSync(this.dataPath)) {
    mkdirp.sync(this.dataPath);
  }

  this._store = levelup(this.levelupStore(this.dataPath), {
    keyEncoding: 'binary',
    valueEncoding: 'binary',
    writeBufferSize: 8 * 1024 * 1024,
    cacheSize: 1024 * 1024 * 1024 // 1 GB of memory for cache.
  });

  setImmediate(callback);

};

  this._store.get(key, opts, function(err, data) {
  this._store.put(key, value, callback);

```
## node_modules/flocore-node/lib/services/block/index.js

```Javascript
BlockService.prototype.onBlock = function(block, callback) {
  var self = this;

  setImmediate(function() {
    callback(null, [{
      type: 'put',
      key: self._encoding.encodeBlockKey(block.rhash()),
      value: self._encoding.encodeBlockValue(block)
    }]);
  });
};
```
## node_modules/flocore-node/lib/services/transaction/index.js

```Javascript
    // block hash
    tx.__blockhash = opts.block.rhash();

    var operations = [{
      key: self._encoding.encodeTransactionKey(tx.txid()),
      value: self._encoding.encodeTransactionValue(tx)
    }];
```

## Find key and value
1. For Block: Key is blockhash .. value is either formatted block information or raw block information
2. For transaction: Key is txhash .. value is either formatter transaction information or raw transaction information

```

// node_modules/flocore-node/test/services/transaction/index.unit.js
var block = Block.fromRaw('010000006a39821735ec18a366d95b391a7ff10dee181a198f1789b0550e0d00000000002b0c80fa52b669022c344c3e09e6bb9698ab90707bb4bb412af3fbf31cfd2163a601514c5a0c011c572aef0f0101000000010000000000000000000000000000000000000000000000000000000000000000ffffffff08045a0c011c022003ffffffff0100f2052a01000000434104c5b694d72e601091fd733c6b18b94795c13e2db6b1474747e7be914b407854cad37cee3058f85373b9f9dbb0014e541c45851d5f85e83a1fd7c45e54423718f3ac00000000', 'hex');
  
var tx = Tx.fromRaw( '0100000004de9b4bb17f627096a9ee0b4528e4eae17df5b5c69edc29704c2e84a7371db29f010000006b483045022100f5b1a0d33b7be291c3953c25f8ae39d98601aa7099a8674daf638a08b86c7173022006ce372da5ad088a1cc6e5c49c2760a1b6f085eb1b51b502211b6bc9508661f9012102ec5e3731e54475dd2902326f43602a03ae3d62753324139163f81f20e787514cffffffff7a1d4e5fc2b8177ec738cd723a16cf2bf493791e55573445fc0df630fe5e2d64010000006b483045022100cf97f6cb8f126703e9768545dfb20ffb10ba78ae3d101aa46775f5a239b075fc02203150c4a89a11eaf5e404f4f96b62efa4455e9525765a025525c7105a7e47b6db012102c01e11b1d331f999bbdb83e8831de503cd52a01e3834a95ccafd615c67703d77ffffffff9e52447116415ca0d0567418a1a4ef8f27be3ff5a96bf87c922f3723d7db5d7c000000006b483045022100f6c117e536701be41a6b0b544d7c3b1091301e4e64a6265b6eb167b15d16959d022076916de4b115e700964194ce36a24cb9105f86482f4abbc63110c3f537cd5770012102ddf84cc7bee2d6a82ac09628a8ad4a26cd449fc528b81e7e6cc615707b8169dfffffffff5815d9750eb3572e30d6fd9df7afb4dbd76e042f3aa4988ac763b3fdf8397f80010000006a473044022028f4402b736066d93d2a32b28ccd3b7a21d84bb58fcd07fe392a611db94cdec5022018902ee0bf2c3c840c1b81ead4e6c87c88c48b2005bf5eea796464e561a620a8012102b6cdd1a6cd129ef796faeedb0b840fcd0ca00c57e16e38e46ee7028d59812ae7ffffffff0220a10700000000001976a914c342bcd1a7784d9842f7386b8b3b8a3d4171a06e88ac59611100000000001976a91449f8c749a9960dc29b5cbe7d2397cea7d26611bb88ac00000000', 'hex');
```  

## FLO Core wallet RPC outputs

Block no 902446 is the index that is giving an error 

```
getblockhash 902446
6a706f66268dd761545374c50cce18c1c30389b1593148721e3a9eacfad669c5
```


```
getblock 6a706f66268dd761545374c50cce18c1c30389b1593148721e3a9eacfad669c5 0
0000002089ae0fde20c59b5dea4976cb31646fa4ec6f3474f4d8331b10a75c315bd0b607743189fc60c50ede8daf8a1ec262e5bfd55713a33acb9bb3288b1851db4dacb4ad280b5effff0f1e000107200102000000010000000000000000000000000000000000000000000000000000000000000000ffffffff04032ec50dffffffff0100f2052a010000001976a91485fda254906a9edfcf1c4c2a50dc9fa124216c0588ac00000000114d4c4720546573746e6574204d696e6572
```


```
getrawtransaction b4ac4ddb51188b28b39bcb3aa31357d5bfe562c21e8aaf8dde0ec560fc893174
02000000010000000000000000000000000000000000000000000000000000000000000000ffffffff04032ec50dffffffff0100f2052a010000001976a91485fda254906a9edfcf1c4c2a50dc9fa124216c0588ac00000000114d4c4720546573746e6574204d696e6572
```

```
"datadir": "/data",
```

