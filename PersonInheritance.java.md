//PersonInheritance.java

package com.capgemini.trg.service;

public class PersonInheritance {

	private float age;
	private String name;
	
	public PersonInheritance() {
		super();
	}

	public PersonInheritance(float age, String name) {
		super();
		this.age = age;
		this.name = name;
	}

	public float getAge() {
		return age;
	}

	public void setAge(float age) {
		this.age = age;
	}

	public String getName() {
		return name;
	}

	public void setName(String name) {
		this.name = name;
	}

	@Override
	public String toString() {
		return "PersonInheritance [age=" + age + ", name=" + name + "]";
	}
	
}
