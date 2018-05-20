 ```java
method 1  
transactionalMethod();  
  private void transactionalMethod(){
        TransactionSynchronizationManager.registerSynchronization(new TransactionSynchronizationAdapter(){
        	@Override
            public void afterCommit(){
                //do stuff right after commit
            	logger.info("yes");

            }
            @Override
            public void afterCompletion(int status){
            	logger.info("wrong");

            }
        });
    }
```