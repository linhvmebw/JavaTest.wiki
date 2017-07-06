



public class MyLinkedList {
	private int[]	cList;
	private int		index	= 0;
	private int		capacity;

	public static void main(String[] args) throws Exception {
		MyLinkedList lst = new MyLinkedList(100);
		lst.append(1);
		lst.append(4);
		lst.append(3);
		lst.append(0);
		lst.append(5);
		lst.append(6);
		System.out.println(lst.toString());

		System.out.println("\nRemove the tail element from a linkedlist");
		lst.remove();
		System.out.println(lst.toString());

		System.out.println("\nRemove all element in the linkedlist that is great than a target value");
		lst.remove(3);
		System.out.println(lst.toString());

		System.out.println("\nAppend an element into the linkedlist");
		lst.append(7);
		System.out.println(lst.toString());

		System.out.println("OK...");
	}

	public MyLinkedList(int capacity) {
		this.capacity = capacity;
		cList = new int[capacity];
	}

	/**
	 * Append an element into the linkedlist
	 * 
	 * @throws Exception
	 */
	public void append(int value) throws Exception {
		if (index > capacity - 1)
			throw new Exception("ArrayIndexOutOfBoundsException");

		cList[index] = value;
		index++;
	}

	/**
	 * Remove the tail element from a linkedlist
	 */
	public void remove() {
		cList[--index] = 0;
	}

	/**
	 * Remove all element in the linkedlist that is great than a target value
	 */
	public void remove(int target) {
		for (int i = 0; i < index; i++) {
			if (cList[i] > target) {
				for (int j = i; j < index; j++) {
					if (j + 1 < index)
						cList[j] = cList[j + 1];
				}
			}
		}

		for (int i = index - 1; i >= 0; i--) {
			if (cList[i] > target) {
				cList[i] = 0;
				index--;
			}
		}
	}

	@Override
	public String toString() {
		String result = "";

		for (int i = 0; i < index; i++) {
			result += cList[i] + ", ";
		}

		if (!result.isEmpty())
			result = result.substring(0, result.length() - 2);

		return result;
	}
}


/*
Notes:
[11:38:58] ebw_DucTA: Demo:
1, 4, 3, 0, 5, 6

Remove the tail element from a linkedlist
1, 4, 3, 0, 5

Remove all element in the linkedlist that is great than a target value
1, 3, 0

Append an element into the linkedlist
1, 3, 0, 7
OK...
[11:39:16 | Edited 11:39:23] ebw_DucTA: 

This is output when run that file
*/