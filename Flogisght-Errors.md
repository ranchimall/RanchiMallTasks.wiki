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

## Find key and value
1. For Block: Key is blockhash .. value is either formatted block information or raw block information
2. For transaction: Key is txhash .. value is either formatter transaction information or raw transaction information
