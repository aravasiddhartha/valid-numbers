# valid-numbers
class Solution(object):
    def isNumber(self, s):
        """
        :type s: str
        :rtype: bool
        """

        s = s.strip()
        if not s:
            return False

        num_seen = False      # have we seen a digit?
        dot_seen = False      # have we seen a dot?
        e_seen = False        # have we seen 'e' or 'E'?
        num_after_e = True    # ensures digit after e/E

        for i, char in enumerate(s):
            if char.isdigit():
                num_seen = True
                if e_seen:
                    num_after_e = True

            elif char in ['+', '-']:
                # sign must appear at start or right after e/E
                if i > 0 and s[i-1] not in ['e', 'E']:
                    return False

            elif char == '.':
                # dot only allowed before e and only once
                if dot_seen or e_seen:
                    return False
                dot_seen = True

            elif char in ['e', 'E']:
                # e/E only once and must come after a number
                if e_seen or not num_seen:
                    return False
                e_seen = True
                num_after_e = False  # must see digit after e/E

            else:
                return False

        return num_seen and num_after_e
