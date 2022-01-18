# Inserting missing transaction and missing block in Flosight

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

```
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

## FLO Core wallet RPC outputs

Block no 902446 is the index that is giving an error 

```getblockhash 902446```
```6a706f66268dd761545374c50cce18c1c30389b1593148721e3a9eacfad669c5```


```getblock 6a706f66268dd761545374c50cce18c1c30389b1593148721e3a9eacfad669c5 0```
```0000002089ae0fde20c59b5dea4976cb31646fa4ec6f3474f4d8331b10a75c315bd0b607743189fc60c50ede8daf8a1ec262e5bfd55713a33acb9bb3288b1851db4dacb4ad280b5effff0f1e000107200102000000010000000000000000000000000000000000000000000000000000000000000000ffffffff04032ec50dffffffff0100f2052a010000001976a91485fda254906a9edfcf1c4c2a50dc9fa124216c0588ac00000000114d4c4720546573746e6574204d696e6572```


```getrawtransaction b4ac4ddb51188b28b39bcb3aa31357d5bfe562c21e8aaf8dde0ec560fc893174```
```02000000010000000000000000000000000000000000000000000000000000000000000000ffffffff04032ec50dffffffff0100f2052a010000001976a91485fda254906a9edfcf1c4c2a50dc9fa124216c0588ac00000000114d4c4720546573746e6574204d696e6572```

```
"datadir": "/data",
```

