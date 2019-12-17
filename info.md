`@SuppressWarnings("unchecked")
	public Class<T> getClassType(){        
		return (Class<T>) ((ParameterizedType) getClass()
                .getGenericSuperclass()).getActualTypeArguments()[0];
	}`