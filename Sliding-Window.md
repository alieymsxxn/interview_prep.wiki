Sliding Window 

DS Involved:
* Array
* String

Two Types are:
* Fixed Size Sliding Window: We have the window size.
* Variable Size Sliding Window: We are not provided the window size.

Pattern:
It the patterns mentioned below are present then there’s an 85% to 90% chance that it’s a Sliding Window problem. Window size is equals to: (end point of window - start point of window) + 1
* It is related to Array or String.
* We have to find sub-array or sub-string based.
* We have a window size in case of Fixed Size Sliding Window problems and a condition in case of Variable Size Sliding Window.
* In case of Fixed Size Sliding Window, we would have to maximize/minimize the sum inside the given window while on the other hand, we would have to maximize/minimize the window size in Variable Size Sliding Window.

Difference b/w Fixed Size and Variable Size Sliding Window:
* In Fixed Size Sliding Window we are given a window size(k). In Variable Size Sliding Window we are given a condition(k) a not the window size.
* In Fixed Size Sliding Window we get a candidate for result when window size is matched. In Variable Size Sliding Window we get a candidate for result when the computational result satisfies the given condition. 
* A new if-condition is added in case of Variable Size Sliding Window, which is: if result > k. It is not observed in case of Fixed Size Sliding Window.
* In Fixed Size Sliding Window we have 2 conditions and in Variable Size Sliding Window we have 3 conditions.

Algorithm Pattern:

Fixed Size Sliding Window

	array = […]
	array_size = int
	window_size = int
	end, start = 0, 0
	while(end < array_size): 	
        # some calculations are performed here depending upon the problem stored in a supposed variable result
	if (end - start + 1) < window_size:
		end = end + 1 	elif  (end - start + 1) == window_size:
		# finding result from the done calculations above
		# removing the part of calculations that has been discarded out of the window
		# sliding the window by code below
		end = end + 1
		start = start + 1
	return result

Variable Size Sliding Window

	array = […]
	array_size = int
	condition = int
	end, start = 0, 0
	while(end < array_size): 	
        # some calculations are performed here depending upon the condition stored in a supposed variable result
	if result < condition:
		end = end + 1 	elif  result == condition:
		# finding result from the done calculations above
		# sliding the window by code below
		end = end + 1
		start = start + 1
	elif result > condition:
		while result > condition:
			# discarding value at start from the result
			# incrementing start by code below
			start = start + 1
		# incrementing end outside while loop by code below
		end = end + 1
	return result

Note: This algorithm could be used in all of the sliding window problems. Most effort is, and should be, allocated to the part where we perform calculations and get our answer out of those calculations when the required window size is obtained. 